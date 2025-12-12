# AccessFlow Framework

A lightweight, extensible, and developer-friendly Android automation framework based on **AccessibilityService**, designed for building complex automation tasks with minimal effort.

基于 **Android 无障碍服务（AccessibilityService）** 的轻量级、可扩展、对开发者友好的自动化框架，用于快速构建复杂自动化任务。

---

## ✨ Features | 功能特性

### English
- 🔧 Simple, readable, and modular automation APIs  
- 🎯 High-level control of AccessibilityService  
- 🧩 Task pipeline & workflow orchestration  
- 📱 UI interaction abstraction (click, input, gesture, find node…)  
- 👀 Real-time event monitoring  
- 📡 Remote assistance support (optional)  
- ⚡ Fast scripting for automation scenarios  
- 🧱 Easy to extend and integrate with existing apps  

### 中文
- 🔧 简洁、易读、模块化的自动化 API  
- 🎯 封装无障碍服务高级控制能力  
- 🧩 自动化任务流程编排与任务管线  
- 📱 UI 交互抽象（点击、输入、手势、查找节点等）  
- 👀 实时事件监听能力  
- 📡 支持远程辅助交互（可选模块）  
- ⚡ 快速编写复杂自动化脚本  
- 🧱 易扩展、易集成、易二次开发  

---

## 🏗️ Architecture Overview | 框架架构

### English
AccessFlow is built with a modular architecture:
- **Core Module** – Accessibility controller & event dispatcher  
- **Automation Module** – High-level interaction APIs  
- **TaskFlow Module** – Task scheduler & workflow executor  
- **Extensions** – Custom plugins for remote assist, monitoring, plugins  

### 中文
AccessFlow 采用模块化架构设计：
- **核心模块** – 无障碍控制器与事件分发  
- **自动化模块** – 高级 UI 交互 API  
- **任务流模块** – 任务调度与流程执行器  
- **扩展模块** – 远程协助、监听器、插件等扩展能力  

---

## 📦 Installation | 安装

### Gradle
```gradle
implementation 'com.accessflow:framework:<version>'
```

*(Version will be added after first release.)*

---

## 🚀 Quick Start | 快速开始

### English
Example: Auto-click a button when it appears.

```kotlin
val service = AccessFlow.service()

service.waitForText("Start").click()
service.findById("com.example:id/btn_ok")?.click()
```

### 中文
示例：当某个按钮出现时自动点击。

```kotlin
val service = AccessFlow.service()

service.waitForText("开始").click()
service.findById("com.example:id/btn_ok")?.click()
```

---

## 📚 Documentation | 文档

Full documentation coming soon.

完整文档即将上线。

---

## 🤝 Contributing | 参与贡献

### English
PRs, issues, and feature requests are welcome!  
Feel free to help improve AccessFlow.

### 中文
欢迎提交 PR、Issue 和功能建议！  
感谢你为 AccessFlow 的成长做出贡献。

---

## 📜 License | 许可证

MIT License  
自由宽松，可商用、可修改。

---

## ⭐ Support the Project | 支持项目

If you like AccessFlow, please star the repository!

如果喜欢 AccessFlow，欢迎点亮 Star！
