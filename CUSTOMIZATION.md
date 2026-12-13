# Titanium 定制版：全设备默认标签栏（平板模式）+ 书签

本目录是 [Titanium Browser for Android](https://github.com/jqssun/android-titanium-browser)（基于 Chromium / GrapheneOS Vanadium）的定制源码，基于官方最新版 **v158.0.8127.92**（Chromium 158）制作。

定制目标：

1. **无论手机还是平板/大屏，默认显示顶部标签栏（tab strip，即"平板模式"标签栏）**。
2. **书签功能**：上游 + Vanadium 已内置完整书签能力，本定制确保入口可用，并给出进一步增强的可选方案。

---

## 一、改了什么

所有改动集中在 `patch.sh` 末尾一个带 `CUSTOM (titanium-tabbed)` 注释的区块。该项目本身就是通过 `patch.sh` 里的 `sed` 命令给 Chromium 源码打补丁来定制的（构建时由 `build.sh` 在 `chromium/src` 目录内执行），因此本定制沿用同一机制。

### 1) 标签栏（核心）

在 Chromium 158 中，是否显示标签栏由两件事决定，缺一不可：

| 决定因素 | 手机默认值 | 平板默认值 | 本定制改动 |
|---|---|---|---|
| 设备形态判断 `DeviceFormFactor.isNonMultiDisplayContextOnTablet()` / `isWindowOnTablet()` / `isTablet()` | `false` | `true` | 恒返回 `true`，让所有设备都被识别为平板 |
| 标签栏高度资源 `tab_strip_height`（`values/dimens.xml`） | `0dp`（不可见） | `40dp`（可见） | 手机端改为 `40dp`，`tab_strip_reserved_top_padding` 改为 `2dp` |

对应补丁（已在 `patch.sh` 中）：

```bash
# 设备形态恒为平板
sed -i 's|return detectScreenWidthBucket(context) >= SCREEN_BUCKET_TABLET;|return true; ...|' ui/android/java/src/org/chromium/ui/base/DeviceFormFactor.java
sed -i 's|return detectScreenWidthBucket(windowAndroid) >= SCREEN_BUCKET_TABLET;|return true; ...|' ui/android/java/src/org/chromium/ui/base/DeviceFormFactor.java
sed -i 's|private static @Nullable Boolean sIsTabletForTesting;|... = true; ...|' ui/android/java/src/org/chromium/ui/base/DeviceFormFactor.java
# 手机资源配置也带标签栏高度
sed -i 's|<dimen name="tab_strip_height">0dp</dimen>|<dimen name="tab_strip_height">40dp</dimen>|' chrome/browser/ui/android/toolbar/java/res/values/dimens.xml
sed -i 's|<dimen name="tab_strip_reserved_top_padding">0dp</dimen>|<dimen name="tab_strip_reserved_top_padding">2dp</dimen>|' chrome/browser/ui/android/toolbar/java/res/values/dimens.xml
```

> **依据**：改动思路参考了开源浏览器 Cromite 的生产级补丁 `Add option to force tablet UI`（原件保存在 `docs/reference-force-tablet-ui-cromite.patch`），并针对 Chromium 158 的真实源码做了精简改编。上述 6 处 `sed` 替换均已在从 Chromium 158 tag 拉取的真实源码上逐条验证命中（见本文第四节）。

### 2) 书签功能

Titanium/Vanadium **已经内置**完整书签能力，无需重复开发：

- **添加/管理书签**：菜单 `⋮` → **书签** → **书签管理器**（新建、编辑、排序、移动、删除）。
- **书签导入/导出**：书签管理器菜单中的 **Import / Export bookmarks**，由 Vanadium 补丁 `patches/0275-import-and-export-bookmarks-feature.patch` 提供（可导入 Chrome/Edge/Opera 导出的 HTML 书签文件）。
- 在平板形态下，地址栏右侧的书签按钮也可能显示，点击即可收藏当前页。

因此书签功能默认已可用。如果你想要更强的"书签栏常驻"效果，见下方"可选增强"。

---

## 二、如何构建

> **重要前提**：本项目是 Chromium 级工程，完整构建需要 **约 30–60 GB 磁盘、较新 Ubuntu、数小时编译时间**。我无法在当前环境替你产出可安装的 APK，请在你自己的机器或 GitHub Actions 上构建。

### 方式 A：GitHub Actions（推荐，最简单）

1. 在 GitHub 上 fork `jqssun/android-titanium-browser`。
2. 用本目录内容覆盖 fork 后的仓库（保留 `.github/workflows/build.yml`）。
3. 按原项目 README 配置仓库 Secrets：`LOCAL_TEST_JKS`、`STORE_TEST_JKS`（base64 编码的签名密钥，见 `common.sh` 的 `set_keys`）。
4. 进入 **Actions → Build → Run workflow** 触发构建，产物在 Releases 或 Actions Artifacts 中。

### 方式 B：本地构建

按原项目 README 的 "Building" 章节准备环境，核心流程即 `./build.sh`：

```bash
# 需先设置 LOCAL_TEST_JKS / STORE_TEST_JKS 环境变量
export LOCAL_TEST_JKS="..."
export STORE_TEST_JKS="..."
./build.sh
```

`build.sh` 会自动：拉取 Chromium 158 源码 → 应用 Vanadium 补丁 → **执行本定制的 `patch.sh`** → gn/ninja 编译 → 签名，输出 arm64-v8a / armeabi-v7a APK 与 AAB。

---

## 三、验证状态与注意事项（务必阅读）

- ✅ **已验证**：6 处 `sed` 替换的目标文本，均取自 Chromium `158.0.8127.92` 的真实源码并在本地副本上逐条测试命中。
- ⚠️ **未验证**：完整编译与真机运行。Chromium 构建体量巨大，本环境不具备编译条件；且上游会随版本微调代码行，`sed` 目标是"按文本匹配"，若官方升级 Chromium 主版本，个别 `sed` 可能不再命中（此时该处补丁静默失效，不影响其余补丁和整体构建）。
- **回滚**：删除 `patch.sh` 中 `CUSTOM (titanium-tabbed)` 区块即可恢复官方行为。
- **风险提示**：强制全设备进入平板 UI 会改变布局与部分交互（大屏布局、菜单排列），在小屏手机上标签栏会占用顶部约 40dp 高度。这是"平板模式"的预期效果。
- **版本绑定**：本定制针对 `158.0.8127.92`（`vanadium/args.gn` 中记录）。升级上游版本后请重新核对补丁目标文本。

---

## 四、改动文件清单

| 文件 | 改动 |
|---|---|
| `patch.sh` | 末尾新增 `CUSTOM (titanium-tabbed)` 补丁区块（标签栏 + 说明） |
| `CUSTOMIZATION.md` | 本说明文档 |
| `docs/reference-force-tablet-ui-cromite.patch` | Cromite 原版"强制平板 UI"补丁，供进一步定制参考 |

其余文件均为官方 Titanium v158.0.8127.92 原样。

---

## 五、可选增强（按需）

1. **书签栏常驻**：可参考 `docs/reference-force-tablet-ui-cromite.patch` 的思路，结合 Chromium 的 bookmarks bar 相关资源定制；工作量较大，且 Android 端书签栏并非默认组件，建议先使用内置的书签管理器。
2. **只在大屏显示标签栏**：去掉本定制的 `DeviceFormFactor` 恒为 `true` 改动，仅保留 `dimens.xml` 的 `tab_strip_height` 改动并配合开关，即可按屏幕宽度动态决定。
3. **增加设置开关**：把 `docs/reference-force-tablet-ui-cromite.patch` 中的 preference / 设置项部分移植进来，让用户在"辅助功能"里自行切换平板模式。

---

*本定制遵循 GPL-2.0 协议，与上游 Titanium / Vanadium / Chromium 一致。*
