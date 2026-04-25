<div align="center">

<img src="images/icon_new.svg" width="128" height="128" alt="Logo">

# 「说点啥 Dev」(BiBi Keyboard Dev)

**基于 [BiBi Keyboard](https://github.com/BryceWG/BiBi-Keyboard) 的 AI 智能语音输入法衍生版本**

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Platform](https://img.shields.io/badge/Platform-Android-green.svg)](https://www.android.com/)
[![Language](https://img.shields.io/badge/Language-Kotlin-blue.svg)](https://kotlinlang.org/)

</div>

> **声明：** 本项目是 [BryceWG/BiBi-Keyboard](https://github.com/BryceWG/BiBi-Keyboard)（「说点啥」）的衍生作品（fork），基于 Apache 2.0 协议进行二次开发。本项目的绝大部分新增代码由 AI 辅助生成。感谢原作者 [BryceWG](https://github.com/BryceWG) 创建了如此优秀的开源项目。

## 本 Fork 新增 / 改进的功能

在原版基础上，本项目主要添加了以下特性：

**ASR 引擎扩展**
- OpenAI Realtime 流式识别支持
- OpenAI ASR 多 Profile 配置
- 阿里云百炼 Qwen3.5-Omni 模型支持
- FunASR MLT Nano 变体 & 语言选择 & 原生 ITN
- FireRedASR V2 引擎
- Soniox 模型版本更新

**性能 & 稳定性**
- 网络预热协调器，优化录音启动速度
- 供应商感知的本地模型超时计算
- ASR 回调按会话隔离，防止串扰
- 模型发现缓存 & PCM 转换优化
- UI 渲染去重与效率提升

**用户体验**
- 初始配置引导页
- ASR / LLM 供应商按「已配置 / 未配置」分组显示
- 备用 ASR 引擎超时阈值灵敏度设置
- 键盘 & AI 编辑面板长按提示
- 保活通知中的实时统计刷新
- 内置提示词多语言支持
- 新版 SyncClipboard (3.11.1) 适配

**调试 & 诊断**
- 自动诊断日志 & 崩溃追踪

## 功能特性

继承自原版「说点啥」的核心功能：

- **多引擎语音识别** — 云端 + 本地 ASR，支持离线
- **悬浮球输入** — 跨输入法使用，任何场景都能语音输入
- **AI 编辑面板** — 语音指令编辑文本
- **LLM 后处理** — 智能修正识别结果
- **Material3 设计** — 现代化界面，Monet 色彩适配
- **多语言界面** — 简体中文、繁体中文、英文、日语

更多功能详见原项目 [README](https://github.com/BryceWG/BiBi-Keyboard)。

## 快速开始

### 系统要求

- Android 10.0 (API 29) 或更高版本
- 麦克风权限（语音识别）
- 悬浮窗权限（可选，悬浮球功能）
- 无障碍权限（可选，自动插入文本）

### 安装

1. 从 [Releases](../../releases) 页面下载最新 APK 并安装
2. 前往 `设置 → 系统 → 语言和输入法 → 管理键盘` 启用「说点啥 Dev」
3. 打开应用设置，选择 ASR 供应商并填入 API 密钥
4. 在任意输入框切换到说点啥 Dev，长按麦克风开始语音输入

### 技术栈

```
Kotlin 2.2.20
Android SDK 36 (Compile SDK 36, Target SDK 35, Min SDK 29)
Material Design 3
Coroutines
OkHttp 5.2.1
sherpa-onnx (本地 ASR)
```

## 许可证

本项目采用 [Apache License 2.0](LICENSE) 许可证。

原始项目 Copyright 2025 BryceWG，本衍生作品的修改部分 Copyright 2025-2026 123hi123。

## 致谢

- [BiBi-Keyboard](https://github.com/BryceWG/BiBi-Keyboard) — 原始项目，由 [BryceWG](https://github.com/BryceWG) 创建
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) — 本地 ASR 模型支持
- [TEN-VAD](https://github.com/TEN-framework/ten-vad) — VAD 模型支持
- [SyncClipboard](https://github.com/Jeric-X/SyncClipboard) — 剪贴板同步后端服务
- [Phosphor](https://github.com/phosphor-icons/homepage) — 应用内图标
- [WaveLineView](https://github.com/Jay-Goo/WaveLineView) — 录音波形动画
