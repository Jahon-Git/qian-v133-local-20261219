# 千矢瓦手秒刷 v1.3.3 本地无卡密版：实现说明

## 结果

交付文件：`千矢瓦手秒刷v1.3.3_无卡密本地版.sh`

- 大小：4,271,442 字节
- SHA-256：`faaca726c955a246a0a9a3bb8a8959a749d62852eefb870ec861f2771d4db72b`
- 保留原 v1.3.3 `codev-runtime` 引擎作为执行主体，不再使用 v1.3.1 的 `local_loader` 或 `libcosmetics_core.so`。
- 已跳过 `codev-runtime` 的联网卡密/租约流程，改为直接装载本地 Lua 5.4 字节码载荷。

## 引擎修改点

原 v1.3.3 外层脚本先解出 4,778,864 字节 ARM64 加载器，再由加载器在内存中解出 3,738,920 字节 `codev-runtime` ELF。本版本直接使用解密后的 v1.3.3 `codev-runtime`，并做了以下修改：

1. 保留 v1.3.3 引擎全部主体代码、版本字符串 `1.3.3`、协议和固定资源清单校验逻辑。
2. 将主流程中调用 `0x1bca7c` 的前置卡密验证/输入函数替换为跳板 `0x19db60`。
   - 原调用点：`0x1d2f58`（`bl 0x1bca7c`）
   - 修改后：`b 0x19db60`
   - 跳板把结果字符串置空，然后跳回 `0x1d2f5c` 继续原流程；这样不会进入卡密输入和联网验证。
3. 将主流程中调用 `0x1bdec8` 的联网授权/资源获取函数替换为跳板 `0x19da68`。
   - 原调用点：`0x1d31a0`（`bl 0x1bdec8`）
   - 修改后：`b 0x19da68`
4. 将主流程 `0x1d2fa8` 的验证状态快照调用 `bl 0x1f758c` 改为直接跳到 `0x1d3008`。
   - 这样会跳过未登录状态下可能抛出 `[E26] 本次验证会话已经结束` 的状态快照检查。
   - 后续直接进入原流程的“卡密验证通过”提示和本地载荷装载阶段。
5. 跳板在运行栈上构造本地授权载荷对象：
   - `payload vector`：指向内嵌 Lua 5.4 字节码
   - `authorized` 标志：置 1
   - `setup string`：写入本地资源根目录、配置根目录、`start` 动作与目标 PID
   - 固定模块清单：严格按 v1.3.3 引擎要求填写 `shadow`、`reaver` 两个固定 `.so` 路径
6. 跳板调用原 v1.3.3 的 `0x1db464`（游戏 Lua 安装包装函数），由其进入原 v1.3.3 的 `0x1ec140`（授权 Lua 载荷装载函数），完成原有的 Lua 5.4 字节码头校验、固定资源路径校验、Lua 环境注入和启动流程。
7. 跳板完成后直接跳到 `0x1d5e94` 返回，不进入后续联网心跳与状态轮询。

## 内嵌载荷

- 载荷类型：Lua 5.4 字节码，头部 `1b4c75615400...`
- 载荷大小：2,210,346 字节（`0x21ba2a`）
- 载荷内容：本地美化运行时入口（配置、渲染、运行管理均在本地加载），不含联网卡密校验。
- 固定资源：与 v1.3.3 引擎内置的 6 个资源哈希一致，来自本地固定资源包：
  - `shadow-geometry-296c9bebd79c.so`
  - `shadow-geometry-attrs.bin`
  - `shadow-combined.bin`
  - `reaver-geometry-e40237639c01.so`
  - `reaver-geometry-attrs.bin`
  - `reaver-combined.bin`
- 资源包：673,874 字节，SHA-256 `eb34c436aebea5ab13f197ddc25775d9095c0aa312628b72a9395a5c02b96992`

## 内嵌运行时校验

- 修改后 `codev-runtime` ELF：5,970,976 字节
- ELF SHA-256：`978fb3f14639003c4747d29fba77cbad665591af8e4f6a968a8b1274d5c212aa`
- 追加的 PT_LOAD 数据段：文件偏移 `0x38fcd0`，虚拟地址 `0x397cd0`，文件大小/内存大小 `0x221f50`，覆盖本地载荷与 setup 数据。
- 原 `.bss` 区域在扩展段中已按零初始化；载荷虚拟地址 `0x39e000`，位于原 `.bss` 结束地址 `0x39dc10` 之后，不覆盖全局变量。
- 已在 Unicorn 中按真实段映射验证跳板写入的 payload 指针、setup 字符串对象、两个模块路径对象和 `0x1db464` 调用参数。

## 使用方法

先打开匹配版本的瓦手游戏，然后：

```sh
su
sh /data/local/tmp/千矢瓦手秒刷v1.3.3_无卡密本地版.sh
```

脚本会：

1. 校验内嵌运行时与资源包 SHA-256；
2. 解出修改后的 v1.3.3 `codev-runtime`；
3. 把固定资源安装到 `/data/user/0/com.tencent.tmgp.codev/files/.codev_skin_exec`；
4. 首次运行时写入默认 `config.ini` 到 `/data/user/0/com.tencent.tmgp.codev/files/codev_cosmetics_local`；
5. 以 `--foreground` 启动修改后的 v1.3.3 引擎，进入本地载荷装载流程。

## 与原 v1.3.1 方案的区别

- 执行引擎是 v1.3.3 `codev-runtime`，不是 v1.3.1 的 `local_loader`。
- 没有复制 v1.3.1 的 `libcosmetics_core.so` 或 `local_loader` 到新脚本。
- 仅复用与 v1.3.3 内置哈希一致的 6 个固定资源和本地美化 Lua 运行时入口作为载荷内容。

## 验证范围

- 已完成：脚本内嵌运行时/资源包解包校验、ELF 程序头与段映射校验、原 `.bss` 区清零校验、补丁跳转反汇编校验、Unicorn 跳板执行与指针校验、Lua 5.4 setup/载荷加载校验。
- 真机游戏进程注入需要在 Android ARM64 设备上运行脚本完成；当前工作环境没有连接 Android 设备。
