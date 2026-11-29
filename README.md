# KdKit

快对 AI（`com.kuaiduizuoye.scan`）的 LSPosed / Vector 增强模块。

- 现代 libxposed 模块（`minApiVersion=102`，`targetApiVersion=102`）
- 去掉开屏、横幅、页签、弹窗、信息流与会员推销
- 设置界面用 Mochi-Compose 搭，玻璃材质由 Kyant Backdrop 渲染（玻璃胶囊悬浮标签栏）
- PK 自动作答（口算 / 诗词 / 成语 / 单词 / 听力）
- 跳过 H5 网址安全检测导致的空白页
- 反调试绕过默认开启（系统属性伪装、TracerPid、栈帧过滤、sh 探测拦截）

当前版本 **1.5.5**，适配快对 **7.11.2 (1880)**，兼容 7.11.0 / 7.10.2 / 7.10.0 / 7.9.0
以及内测构建 6.21.11 (1865)。

## 下载

见本仓库 [Releases](https://github.com/Xposed-Modules-Repo/io.github.xalor888.kdkit/releases)。

每个 release 附带 `KdKit-<版本>.apk` 与同名 `.sha256` 校验文件。

## 1.5.5 更新

- 设置界面整体换成 Mochi-Compose：概览 / 选项两页 + 玻璃悬浮标签栏，玻璃由 Kyant Backdrop 渲染。
  MIUIX（`miuix-ui` / `miuix-preference`）与自绘玻璃全部移除
- 图标改成自绘（24 网格 / 2px 圆头），不再依赖图标库
- 底栏让位改为自动计算，列表末项不再被胶囊遮住
- 修复健康卡图标名写错退化成空心圆、详情弹窗「恢复默认」被挤掉一个字、引导首屏中间大片留白
- 43 个功能、39 条设置文案、配置通道与检查更新逻辑均未改动

## 源码与文档

<https://github.com/xalor888/KdKit>

## 安装

1. 安装 APK；
2. 在 LSPosed / Vector 里启用 **KdKit**，作用域勾选 **快对**（`com.kuaiduizuoye.scan`）；
3. 强制停止快对，再重新打开；
4. 打开 KdKit，点「推荐配置」。

安装包名为 `io.github.xalor888.kdkit`；旧版本 `dev.xalor.kdkit` 不会覆盖升级，
请先卸载旧包再安装，并在新包中重新设置模块开关。

## License

MIT
