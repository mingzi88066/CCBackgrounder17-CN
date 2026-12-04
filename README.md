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

## 安装包与越狱环境

`packages/` 里有两个布局不同的包，按越狱类型选，**不要装错**：

| 越狱类型 | 包名 | 架构字段 | 文件布局 |
| --- | --- | --- | --- |
| Dopamine / 传统无根（rootless） | `..._1.0.4_iphoneos-arm64.deb` | `iphoneos-arm64` | `/var/jb/Library/...` |
| 隐根 rootHide（roothide） | `..._1.0.5_iphoneos-arm64e.deb` | `iphoneos-arm64e` | 直接落在 jbroot 根：`Library/...` |

隐根版等价于 rootless 包经 rootHide Patcher 转换后的结果：去掉 `var/jb` 前缀、`Architecture` 改为 `iphoneos-arm64e`。插件二进制本身已带 `@loader_path/.jbroot/...` 的 rpath，两种环境共用同一份 arm64e 二进制，无需再手工转换。

## 从源码构建

需要 macOS 或 Linux 上的 [Theos](https://theos.dev) 环境，并准备 iOS 14.5+ SDK：

```bash
export THEOS=$HOME/theos
make clean
make package FINALPACKAGE=1
```

产物位于 `packages/` 目录。

### 关于 Linux 构建（重要）

Linux 上的 Theos 可以完成编译，但**产物无法在 iOS 17 设备上安全运行**，原因有两层：

1. Ubuntu 的 clang 虽接受 `-target arm64e`，但不会生成 arm64e 的指针认证代码（无 `pacibsp`），也不会生成 `__auth_stubs` / `__auth_got`；
2. LLVM `ld64.lld` 没有 arm64e 后端：`-arch arm64e` 只会写出 `cpusubtype = ARM64_ALL`，即使手工把头部改成 `0x80000002`、再改用 `-fixup_chains` 绕过 `bad bind opcode`，产物仍然缺少 arm64e 的认证桩，注入 SpringBoard 后会崩溃进安全模式。

因此 `packages/` 里的中文版安装包是以**原作者编译并签名的 arm64e 二进制**为底包，仅替换了本地化资源（`Root.plist`、`Info.plist`）与 `control`，二进制未做任何改动。要在 Linux 上从源码构建只适合查看编译流程，实际装机请用 macOS + Xcode 工具链（Apple 的 clang/ld64 才能产出合规的 arm64e）。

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
