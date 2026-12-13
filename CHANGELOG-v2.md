# Titanium 158 定制版 v2 —— 新增功能盘点 & 打包说明

产物：`Titanium-158-tabbed-v2-arm64-v8a.apk`（339,987,827 字节，arm64-v8a，minSdk 29）
基线：官方 Titanium Browser 158.0.8127.92（`io.github.jqssun.helium`，versionCode 812709274）

---

## 一、v2 相对 v1 加了什么

v2 源码与 v1 的差异只有 5 个文件，其中真正影响功能的是 `patch.sh` 末尾新增的「第二批」补丁（+59 行），另外 4 个文件是构建/工程改动。

### 功能 A：标签栏最前面多了一个「倒三角」标签搜索按钮

- 源码做法：把 `kTabSearchForDesktop` 这个 feature flag 从 DISABLED 改成 ENABLED，Java 侧 `TAB_SEARCH_FOR_DESKTOP` 的默认值从 `false` 改成 `true`。
- 效果：平板标签栏（StripLayoutHelper）最左侧出现一枚倒三角/搜索图标按钮，点击直接呼出「搜索标签页」浮层，不用再长按或进菜单。宽度由 `ic_manage_search_16dp` 决定，关闭时宽度为 0 所以看不见。

### 功能 B：Android Vertical Tabs（垂直标签页）默认开启

- 源码做法：`kAndroidVerticalTabs` 从 DISABLED 改 ENABLED；Java 侧 `sAndroidVerticalTabs` 默认值改 `true`；`ANDROID_VERTICAL_TABS` 的 `"enable_by_default"` 参数默认值改 `true`。
- 效果：装上就是「侧边竖排标签页」形态，不再需要手动去 chrome://flags 打开。开启前提是设备被识别为平板 —— 这一点 v1 的强制平板补丁已经满足。

### 功能 C：垂直标签页侧栏里的标签页搜索

- 这一项 M158 上游已经内建（`TabSearchEntryPoint.VERTICAL_TABS`、`VerticalTabsActionDelegate.openTabSearch()`），v2 没有为它写新代码，B 一开它就自动出现：侧栏顶部多一个搜索入口，可按标题搜已开标签。

### 其余（工程侧，不影响功能）

- `common.sh`：没有 `LOCAL_TEST_JKS` / `STORE_TEST_JKS` 时会自动生成自签名密钥（RSA-2048，alias/pass 都是 `titanium`），省掉配置签名的手续。
- `.github/workflows/build.yml`：改名「Build Titanium (tabbed + bookmarks)」，新增 `publish_release` 输入，去掉回推上游的 Update 步骤和定时任务，产物改成 upload-artifact（`titanium-tabbed-apks`），runner 默认 `self-hosted`，超时 600 分钟。
- 新增 `CLOUD_BUILD.md`：明确说免费 `ubuntu-latest` 只有 14GB 磁盘，编不动 Chromium，必须 self-hosted 或付费大 runner。

> 一句话：v2 不是新写功能，而是把 M158 里已经存在、默认关着的三项能力「默认打开」。

---

## 二、这个 APK 是怎么做出来的

本机 2 核 / 4GB，Chromium 全量编译要 8 核以上 + 16GB 内存 + 60GB 磁盘、跑几小时，必然 OOM，所以走的是「官方预编译包 + 定点字节级改写」：

| 目标 | 手段 | 位置 |
|---|---|---|
| 强制识别为平板（v1 起） | resources.arsc 里 `screen_width_bucket` 默认值 1→2 | 4 字节 |
| 标签栏高度 0dp→40dp | resources.arsc 里 `tab_strip_height` | 4 字节 |
| 标签栏顶部留白 0→2dp | resources.arsc 里 `tab_strip_reserved_top_padding` | 4 字节 |
| 垂直标签页判定恒真 | smali `e9i.e(Context)` 里 flag 结果强制置 1 | classes.dex |
| 垂直标签页 default on | smali `sk2` 里 `enable_by_default` 参数 0x0→0x1 | classes.dex |
| 标签搜索按钮存在 | smali `esg` 两处 ViewStub/PropertyModel 分支强制 true | classes.dex |
| 标签搜索按钮有宽度 | smali `haf`（StripLayoutHelper）宽度判定强制 true | classes.dex |

除上述位置，`resources.arsc` 其余 4250 个 zip 条目、`libchrome.so`、所有 `.pak`、`classes2.dex` 全部原样未动。

打包链路：apktool 反编译 → 改 smali → 重汇编 `classes.dex`（18566 个类，方法数与原包一致）→ 塞回已打好资源补丁的 APK → `zipalign -P 16` → `apksigner`（v2+v3 签名，RSA-4096，密钥同 v1 的 `titanium-key.jks`）。

校验：`zipalign -c -P 16` 通过；`unzip -t` 无错误；`aapt2 dump badging` 包名/版本/minSdk 正常；三个资源值实测为 2 / 40dp / 2dp；`classes.dex` 内 5 处补丁指令已用 dexdump 逐条确认存在。

---

## 三、做不到的部分（需要说清楚）

- **C++ 层 feature flag 的默认值改不了**。`kTabSearchForDesktop`、`kAndroidVerticalTabs` 的 ENABLED 写在 `libchrome.so` 里的 `base::FeatureList`，预编译包里只能改 Java 侧的实际判定逻辑（上面那 5 处）。效果等同，但 `chrome://flags` 里这两项的显示状态不会变成「Enabled」——如果某个入口走了纯 native 判定，仍可能需要去 flags 里手动打开：
  - `chrome://flags/#android-vertical-tabs`
  - `chrome://flags/#tab-search-for-desktop`
- **没有真机验证**。手头无 Android 设备，逻辑路径是按源码调用链改的，装上去如果某一项没生效，最可能就是还有第二个运行时开关。
- **签名与官方不同**，必须先卸载官方 Titanium（会丢该 App 内的本地数据/书签同步凭据，Chrome 账号同步的云端数据不受影响）。

## 四、安装

1. 卸载已装的官方 Titanium（或 v1 定制版）。
2. 安装 `Titanium-158-tabbed-v2-arm64-v8a.apk`（arm64 设备；armeabi-v7a 需要另打）。
3. 打开后确认三件事：标签栏最左侧有无倒三角按钮 → 点它能否呼出标签搜索；标签页是否在左侧竖排；侧栏顶部有无搜索入口。
