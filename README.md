# 乐信 · lexin

微信界面美化 + 本地功能增强的 **LSPosed / Xposed 模块**（包名 `io.github.lex0m.lexin`）。

主仓库：[lex0m/lexin](https://github.com/lex0m/lexin)

- 版本：`1.7.23`（versionCode 72）
- 适用：Android 9 ~ 16 · 微信 8.0.72 ~ 8.0.80
- 纯 Java、无 Gradle、无第三方依赖；除「每日一言」外不联网

## 功能

- **界面**：全屏背景、列表卡片化、聊天条独立成卡、悬浮底栏、毛玻璃（Android 12+）、顶部跟随、每日一言
- **聊天**：防撤回（sysmsg + 消息库双路）、撤回标记、朋友圈保留、自动原图、骰子猜拳、批量分类标签
- **转发与导出**：转发增强、一键转发、语音导出转 MP3、自动语音转文字
- **工具**：去广告、步数修改、环境隐蔽、诊断导出

全部在设备上完成，不改一条上行报文。

## 安装

1. 从 Releases 下载 `lexin-1.7.23.apk`
2. 在 LSPosed / Vector 中启用「乐信」，作用域勾选微信，强行停止微信后重开
3. 打开微信 → 我 → 设置 → 更多 → 关怀模式 → 长按「开启」进入面板

免 root（LSPatch / NPatch）用法见主仓库的[免 root 新手教程](https://github.com/lex0m/lexin/blob/main/免root新手指南.md)。

## 更新日志

### 1.7.23（2026-12-01）

- 微信版本读取失败可重试，两个读取入口共用同一份快照；64 位版本码完整保留；带文字后缀的版本用三段名索引锚点
- 锚点学习缓存按完整版本身份隔离，未知版本不读写共享缓存
- 框架识别只看宿主 base/split 的注入产物，不拿文件名或 loader 关系当证据；判不出来显示「Xposed API（实现未确认）」
- 内嵌框架下不再仅凭框架标签拒绝启动转码组件
- Android 9 目录监听改用 `MediaStore.Files`，注册失败可重试
- 前台服务失败/超时即停，不再闹钟复活；Android 15 + target 35 不从开机广播起 `dataSync` 服务
- 修复框架识别在「实现未确认」时每次快照都要重扫 286 MB 宿主 APK 的性能问题

完整更新日志见[主仓库 README](https://github.com/lex0m/lexin#更新日志)。

## 许可

MIT · 作者 lex
