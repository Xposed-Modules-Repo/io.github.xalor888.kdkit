# KdKit

快对 AI（`com.kuaiduizuoye.scan`）的 LSPosed / Vector 增强模块。

- 现代 libxposed 模块（`minApiVersion=102`，`targetApiVersion=102`）
- 去掉开屏、横幅、页签、弹窗、信息流与会员推销
- MIUIX 原生风格设置界面（概览 / 选项两页 + 悬浮胶囊底栏）
- PK 自动作答（口算 / 诗词 / 成语 / 单词 / 听力）
- 跳过 H5 网址安全检测导致的空白页
- 反调试绕过默认开启（系统属性伪装、TracerPid、栈帧过滤、sh 探测拦截）

当前版本 **1.5.4**，适配快对 **7.11.2 (1880)**，兼容 7.11.0 / 7.10.2 / 7.10.0 / 7.9.0
以及内测构建 6.21.11 (1865)。

## 下载

见本仓库 [Releases](https://github.com/Xposed-Modules-Repo/io.github.xalor888.kdkit/releases)。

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
