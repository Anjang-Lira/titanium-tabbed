# Titanium 158 全设备标签栏版（APK 改造说明）

## 一、成品

| 项目 | 内容 |
|---|---|
| 文件名 | `Titanium-158.0.8127.92-tabbed-arm64-v8a.apk` |
| 体积 | 337.8 MB |
| 版本 | 158.0.8127.92（Chromium 158，与官方最新 release 同版本） |
| 架构 | arm64-v8a（Z Flip 3 等 64 位设备可直接装） |
| 包名 | `io.github.jqssun.helium` |
| SHA-256 | `8cd39404d82f4a305b9ada7c44c46b90347be1b80e39012d49aca33944fdcd64` |
| 签名 | 自签 RSA-4096，证书 `CN=Titanium Tabbed Custom`（v3 方案已验证通过） |

签名密钥：`titanium-key.jks`（alias `titanium`，库密码与密钥密码均为 `titanium123`）。
**这个 keystore 一定要留着**，以后装新版必须用同一把钥匙签，否则只能卸载重装、书签/登录态会丢。

## 二、这台机器为什么不是"编译"出来的

你带来的源码是 Chromium 级工程：拉全量源码 + gclient sync 约 30–40 GB，ninja 全量编译在 8 核以上机器也要数小时。当前环境是 **2 核 / 4 GB 内存**，链接 `chrome_public_apk` 阶段必然 OOM，编译路线在这里不成立。

所以改用**等价的效果改造**：直接对官方 v158 arm64 官方 APK 做定点改写，只改资源表里的 3 个数值，其余 4250 个条目字节级原样保留（`classes.dex`、`libchrome.so`、pak 全部未动）。这样既拿到了你要的"全设备平板标签栏"，也没有 aapt2 重编译、smali 重汇编带来的破坏风险。

## 三、改了什么（共 3 处，全部在 `resources.arsc`）

Chromium 判断"是不是平板"的唯一源头是一个 integer 资源 `screen_width_bucket`（原 `DeviceFormFactor` 的 3 个 `isTablet` 类方法全都读它）：

| 资源 ID | 原值 | 改后 | 作用 |
|---|---|---|---|
| `0x7f0c0045` integer `screen_width_bucket` | `1`（手机） | `2`（平板） | 所有设备被识别为平板：走 `toolbar_tablet` 布局、启用顶部标签栏、桌面式菜单 |
| `0x7f080d11` dimen `tab_strip_height` | `0dp`（手机） | `40dp` | 给标签栏留出真实高度（原本手机上是 0dp，即使判定为平板也看不见） |
| `0x7f080d14` dimen `tab_strip_reserved_top_padding` | `0dp` | `2dp` | 标签栏与工具栏之间的 2dp 安全间距（与平板配置一致） |

依据：Chromium 158.0.8127.92 源码中 `chrome/browser/ui/android/toolbar/java/res/values/dimens.xml` 与 `values-sw600dp/dimens.xml` 的取值，以及官方手机布局 `control_container.xml` 本身就把 `@dimen/tab_strip_height` 用作工具栏 `layout_marginTop`——说明手机包内已经具备标签栏的布局与资源，只是被形态判断关掉了。

书签：Vanadium 补丁自带的书签管理器与导入/导出在官方包里本来就有（菜单 `⋮` → 书签），未做改动。

## 四、装之前

1. **必须先卸载官方 Titanium / Helium**（签名不同，覆盖安装会报 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`）。卸载会清掉数据，介意就先用官方版导出书签。
2. 安装：手机上直接点 APK；或 `adb install -r Titanium-158.0.8127.92-tabbed-arm64-v8a.apk`。
3. 首次启动若提示"未知来源"正常，允许即可。

## 五、已验证 / 未验证

已验证：
- 官方 v158.0.8127.92 release APK 为底包，仅 3 处 4 字节数值改写；
- `aapt2 dump badging` 包名/版本/minSdk 29/targetSdk 36 正常，资源表 20252 项可正常解析；
- zip 条目数与原包一致（4253），压缩方式完全未变，`unzip -t` 无错误；
- `zipalign -c -P 16` 通过（16 KB 页对齐），`apksigner verify` v3 通过。

未验证（这里没有安卓真机/模拟器，无法代劳）：
- 实际运行与标签栏是否如预期出现在小屏手机上。最可能的表现是：顶部出现 40dp 高的标签条、工具栏下移、界面变为平板式菜单；如果个别机型上标签栏仍不出现，说明还有第二个运行时开关（源码级需要像 Cromite 那样连带改 `StripLayoutHelper` / `TabbedRootUiCoordinator` 等 30 多个文件），那只能靠真正的源码编译。

## 六、要真正源码级定制时的路线

你带来的 `titanium-tabbed/` 目录（含 `patch.sh` 的 CUSTOM 区块、`CUSTOMIZATION.md`）保持原样未动。可行路径：

- 有 8 核以上、32 GB 内存、60 GB 空闲的 Linux 机器：按 README 设置 `LOCAL_TEST_JKS` / `STORE_TEST_JKS` 后 `./build.sh`；
- 或 fork 官方仓库，用 self-hosted runner 跑 `.github/workflows/build.yml`（GitHub 托管 runner 磁盘不够，官方默认就是 self-hosted）。
