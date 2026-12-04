# CCBackgrounder17 中文版

为 iOS 17 控制中心添加「后台运行」开关的越狱插件：打开开关后，当前前台 App 进入后台时仍会保持前台运行状态（不再被系统挂起）。也可以为指定 App 设置自动开启，省去每次手动点按。

> 原项目：[0xkuj/CCBackgrounder17](https://github.com/0xkuj/CCBackgrounder17)　｜　本仓库为中文汉化版本，仅对界面文案、包描述与文档做了本地化，核心逻辑未改动。

## 功能

- **控制中心开关**：在控制中心添加「后台运行」模块，一键切换当前前台 App 的后台保活状态。
- **自动切换**：在设置中开启后，打开指定 App 时会自动点亮该开关。
- **按 App 配置**：通过 AltList 应用列表多选，精确指定哪些 App 需要自动保活。
- **状态回写**：App 退出后自动取消保活标记，避免状态残留。

## 兼容性

| 项目 | 要求 |
| --- | --- |
| 系统版本 | iOS 17.0 及以上 |
| 越狱环境 | Dopamine（rootless）、palera1n rootless 等无根越狱 |
| 依赖 | mobilesubstrate、CCSupport（com.opa334.ccsupport）、AltList（com.opa334.altlist） |

## 安装

1. 下载 `packages/` 目录下的 `.deb` 安装包；
2. 用 Sileo / Zebra / Filza 安装，或执行 `dpkg -i com.0xkuj.ccbackgrounder17_*.deb`；
3. 注销（respring）后，进入「设置 → CCBackgrounder17」进行配置；
4. 在控制中心编辑界面添加「后台运行」模块。

> 本项目是越狱插件（SpringBoard 注入 + 控制中心 Bundle + 设置面板），没有可独立运行的 App 主体，因此构建产物是 `.deb` 安装包而不是 `.ipa`。侧载 IPA 无法注入 SpringBoard，也就无法实现该功能。

## 使用说明

- 控制中心里的开关只作用于**当前前台 App**；切换 App 后需要重新点按。
- 开启「自动切换开关」并在下方列表勾选 App 后，每次打开该 App 会自动开启保活。
- 部分 App 自身会在后台主动退出或崩溃重启，保活无法覆盖这种情况。

## 从源码构建

需要 macOS 或 Linux 上的 [Theos](https://theos.dev) 环境，并准备 iOS 14.5+ SDK：

```bash
export THEOS=$HOME/theos
make clean
make package FINALPACKAGE=1
```

产物位于 `packages/` 目录。

### Linux 下构建的注意事项

已经在 macOS 之外的 Linux 环境验证过可以完整构建：

1. `THEOS_PACKAGE_SCHEME = rootless`，安装路径落在 `/var/jb` 前缀下（Dopamine 等无根越狱必需）。
2. 需要自备 iOS SDK 与可用签名工具（`ldid`），并链接 `AltList` 的 tbd 存根（install-name 用 `@rpath/AltList.framework/AltList`，否则 rootless 下会去 `/Library/Frameworks` 找）。
3. **LLVM 的 `ld64.lld` 不支持 arm64e**：即使 arch 传 `arm64e`，产出的 Mach-O 头部仍是 `ARM64_ALL`；而 dyld 在 arm64e 进程中按 arm64e 规则解析绑定信息，遇到 lld 生成的经典 bind 操作码会报 `bad bind opcode 0x00`。本仓库的做法是：链接时使用 `-fixup_chains`（链式修复表，不再写 bind 操作码），arm64e 这一遍按 arm64 链接，再在 `lipo` 合并前把该切片的 `cpusubtype` 修正为 `0x80000002`（`CPU_SUBTYPE_ARM64E | PTRAUTH_ABI`），最后合并、签名，得到 `arm64 + arm64e` 通用二进制。

## 目录结构

```
CCBackgrounder17.xm              控制中心开关模块
CCBackgrounder17Core/            SpringBoard 注入（FBScene / SBApplication Hook）
CCBackgrounder17Prefs/           设置面板（PreferenceBundle）
Resources/                       控制中心 Bundle 资源
```

## 致谢与声明

- 原作者：**0xkuj**（[GitHub](https://github.com/0xkuj)），本项目遵循原仓库的开源许可。
- 中文汉化：mingzi，仅涉及文案与文档，不改变插件行为。
- 请自行评估使用风险，因使用本插件导致的设备异常、数据丢失或账号问题由使用者自行承担。
