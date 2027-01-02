# KdKit

快对 AI（`com.kuaiduizuoye.scan`）的 LSPosed / Vector 增强模块。

- 去掉开屏、横幅、页签、弹窗、信息流与第三方广告 SDK
- 清理会员推销（首页卡片、底部支付弹窗、「我的」VIP 卡、推广清单）
- 视频讲解解锁与自动下载、书籍高清/缩放、去水印、PK 自动作答
- 跳过强制更新、首次引导、网址安全检测、退出守卫等卡人提示
- 支持免 root：LSPatch 内嵌单包 / 双包；也支持 Zygisk（Magisk / KernelSU + ZygiskNext/ReZygisk）

当前版本 **2.0.8 (80)**，主基线快对 **7.14.2 (1930)**。

兼容：7.14.2 (1930)、7.14.0 (1920)、7.13.2 (1910)、7.13.0 (1900)、7.12.0 (1890)、7.11.2 (1880)、7.11.0 (1870)、7.10.2 (1860)、7.10.0 (1850)、7.9.0 (1840)；内测线 6.24.13 (1925)、6.21.11 (1865)。

## 下载

见本仓库 [Releases](https://github.com/Xposed-Modules-Repo/io.github.xalor888.kdkit/releases)。

每个 release 附带：

- `KdKit-<版本>.apk` 与 `.sha256`：libxposed 模块（LSPosed / Vector / LSPatch）
- `KdKit-zygisk-<版本>.zip` 与 `.sha256`：Zygisk 自给自足模块（Magisk / KernelSU）

## 2.0.8 更新

- **视频下载存为标准 MP4，相册直接可见**：修复 2.0.7 存成 `.ts` 导致 `MediaStore` 无时长/宽高、相册与文件管理不显示的问题；下载后无损重封装为 `.mp4` 放进 `Movies/KdKit` 并补 `ctts` 表（不重编码，非会员片源仍受服务端试看时长限制）。
- **修自家 `AntiDetect` 误拦下载缓存**：`kdkit` 文件名不再被模块自己的文件过滤钩子误伤（仅本模块线程豁免，其它线程照常拦截）。

## 2.0.7 更新

- **设置入口统一优先打开真模块设置界面（MainActivity）**：修掉 2.0.6 免 root 仍弹原生 CheckBox 框的问题，自动跳过模块新手引导；绕过宿主吞 `ActivityNotFoundException` 的基类重写，纯单包未装独立应用时才回退内置页
- **内置配置双端同步且不拽起快对**：宿主每 1.5s 拉取本用户 `KdConfigProvider`，内置页写开关同步回写 Provider；设置页拨开关留在设置页，不再拉起主空间快对
- **视频讲解加「下载视频」按钮**：修抓流地址 bug（`BaseVideoView.setUrl`），播放页右上角按钮点一下才下；Toast 如实报段数与秒数
- **新增「禁用视频悬浮窗」开关（默认开）**：隐藏并收起解答页浮动视频小窗；修 `GATE2_JS` 导致悬浮窗关不掉的 bug
- **文案与打包修正**：说明非会员服务端通常只下发试看片源（不承诺完整正片）；修 `-Pkdkit.zygiskApi` 普通/Zygisk 构建缓存串包

## 2.0.6 更新

- 适配快对 7.14.2 / 1930：与 6.24.13 / 1925 内测包 smali 逐字节相同，复用第六套 R8 映射；HostMap 指纹 41/41、钩子目标 233/233、签名 186 吻合 / 0 不符
- 免 root（LSPatch / Zygisk）设置入口固定弹出宿主内设置页，不再因装了独立 KdKit 而跳转；内置设置页写当前宿主实例自己的 kdkit_host，双开 / 应用分身数据独立时各写各的，冷启动保持
- 登录态模拟器实测：短信登录与冷启动保持、开屏 / 广告位 / 会员推广清理、相册搜题、视频讲解解锁与 HLS 下载、内置设置持久化均通过

## 2.0.5 更新

- **Zygisk 全量可用并随包发布**：`KdKit-zygisk-<版本>.zip` 现在覆盖完整 54 个功能（此前实际只覆盖视频讲解门控）
- 修复 Zygisk 注入链路：宿主类加载器就绪后启动 `HookCore.start()`；loader 补编 `inline_hook.cpp`；`libxposed.api` 随 APK 打包；dex 用单个 `InMemoryDexClassLoader` 加载；LSPlant 多钩子链；hidden API 豁免（`ExitGuard` 5 条钩子齐全）
- 快对 7.14.0 / 1920 冷启动实测：`HookCore audit: ready 52/52 features, hooks 195 ok / 0 failed / 0 skipped`，开屏/广告位/会员推广拦截、配置推送与冷重启保持均正常
- 2.0.4 的修复保留：单包设置写 `kdkit_host` 持久化、双包入口用 `KdConfigProvider` 探测、设置入口改 JS 桥（不再出现 `ERR_UNKNOWN_URL_SCHEME`）、非热开关迟到补装

## 2.0.4 更新

- **免 root 单包修复**：内置设置页的开关改走 `KdConfigPush.setValuesInHost` 写宿主 `kdkit_host`（冷启动实际读取的那份），修掉「拨完立即生效、重启后恢复默认」；「恢复推荐配置」改用与独立设置页相同的推荐集合
- **免 root 双包修复**：Android 11+ 包可见性会拦 `getPackageInfo` / `queryIntentActivities`，设置入口改用已导出的 `KdConfigProvider` 探测独立设置应用；装了独立 APK 时点击直达完整设置页，未装则弹内置设置页
- **配置迟读补装**：宿主配置异步加载完成后补一次非热开关启停与 gates 重算，`robust_probe` 等 `hot=false` 开关不再受启动时序影响
- **设置入口不再跳到错误页**：点击「KdKit 模块设置」改走 WebView JS 桥 `kdkitNative.openSettings()` 直连原生，不再加载 `kdkit://open-settings`，修掉返回后停在 `net::ERR_UNKNOWN_URL_SCHEME`、入口行消失要重进设置页的问题
- 2.0.3 起适配快对 7.14.0 / 1920（正式版）与 6.24.13 / 1925（内测版）：HostMap 新增两套 R8 映射，41 条逻辑目标核对通过

## 安装

### root：LSPosed / Vector

1. 安装 APK；
2. 在 LSPosed / Vector 里启用 **KdKit**，作用域勾选 **快对**（`com.kuaiduizuoye.scan`）；
3. 强制停止快对，再重新打开；
4. 打开 KdKit，点「推荐配置」。

### 免 root：LSPatch 内嵌

- **单包**：用 LSPatch 本地模式把 KdKit 模块内嵌进快对原版 APK，只装这个改包即可。快对「我的 → 设置 → KdKit 模块设置」弹出内置原生设置页，开关写入宿主自己的配置，重启保持。
- **双包**：在单包基础上再装一个独立 KdKit APK。点同一个入口会拉起完整设置应用，改完开关经 Intent 推送到宿主并持久化。
- 含快对本体的改包不公开分发，请自行用快对原版 APK 与 KdKit 模块打包；本仓库只发布纯模块 APK。

### root：Zygisk（Magisk / KernelSU）

1. 确认设备有 Zygisk 环境：Magisk 开启内置 Zygisk（或改用 ZygiskNext）；
   KernelSU 本体不带 Zygisk，需安装 ZygiskNext / ReZygisk（或 KernelSU Next 的内置 Zygisk）
2. 刷入 `KdKit-zygisk-<版本>.zip` 并重启（模块 id：`kdkit_zygisk`）
3. 打开快对即生效；需要改开关时可选装同版本 `KdKit-<版本>.apk`（独立设置应用会把配置推送到宿主）

Zygisk 模块目前只提供 `arm64-v8a` loader（`zygisk/arm64-v8a.so`），内含 `kdkit.apk` 作模块本体。

安装包名为 `io.github.xalor888.kdkit`；旧版本 `dev.xalor.kdkit` 不会覆盖升级，请先卸载旧包再安装，并在新包中重新设置模块开关。

## 功能概览

54 个开关，分 5 组：

| 组 | 项数 | 解决的问题 |
|---|---|---|
| 去广告 | 8 | 开屏、主页横幅、页签、弹窗、信息流、推广清理、广告位配置、第三方广告 SDK |
| 内容与会员 | 12 | 会员标识、视频讲解解锁/下载、拍题家长验证、去水印、大图水印、弹窗门控、会员推广/VIP 页签、书籍下载/高清/缩放 |
| 省心开关 | 11 | 接收设置推送、输入框、强制更新、首次引导、网址安全检测、退出守卫、模块入口、推送守卫、反调试绕过、允许截屏、隐私政策链接 |
| 答题助手 | 1 | 口算 / 诗词 / 成语 / 单词 / 听力 PK 自动作答 |
| 诊断与抓取 | 22 | 排障用观测，默认全关 |

模块只改客户端显示与客户端门禁，不改服务端鉴权、不伪造付费状态；「视频讲解」不伪造服务端票据，「看广告换完整讲解」仍须真的看完广告。

## 源码与文档

<https://github.com/xalor888/KdKit>

## License

MIT
