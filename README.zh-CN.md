<div align="center">

<img src="assets/brandmark.svg" alt="HandoffGlass" width="76" height="76" />

# HandoffGlass

**让 Agent 在真实界面上指引你的下一步操作。**

[English](README.md) · [**简体中文**](README.zh-CN.md)

</div>

当 Agent 需要你亲自操作桌面应用时，HandoffGlass 可以直接在真实界面上圈出按钮、指向菜单或高亮输入框，并在标记旁说明下一步。你完成操作后，Agent 可以重新核对界面状态，再继续原来的任务。

HandoffGlass 是面向现有 Agent 的本地桌面视觉协作工具，提供 Codex 原生插件及其他宿主接入方式。

![HandoffGlass 圈出每日提醒开关，旁边显示步骤卡片](assets/desktop-guidance-zh-CN.png)

*在示例应用中，Agent 圈出「每日提醒」开关，提示你打开它。*

## 一句话安装

把这句话发给本机 Codex：

```text
请按 https://github.com/BurntRoses/handoffglass/blob/main/docs/INSTALL_AGENT.md 在我的本机 Codex 安装 HandoffGlass 原生插件，检查安装是否成功，并告诉我怎么在新聊天里确认连接。
```

插件在本机运行。装好后，新开一个聊天加载工具。也可以查看 [Codex 手动安装步骤](docs/CODEX_PLUGIN.md)或[其他 Agent 的接入方式](docs/HARNESS_PLUGINS.md)。

## 特色功能

- **即时标注**：只需指出一个位置时，Agent 可以直接画一个标记，你可以照常操作原应用。
- **操作后接续**：点击「我已完成」，Agent 可以回到原应用核对结果，再给出下一步。点「我没有找到」，Agent 可以重新查看界面并更新标记。
- **自适应配色**：根据可用的背景颜色选择清晰的标记，深浅双描边保持边缘可辨。
- **人工确认与结果核验**：用户报告完成与实际界面状态分别记录，Agent 可重新检查操作结果再继续任务。
- **本地偏好记忆**：视觉风格、动效、语言和密度由用户设置并保存在本机，不自动读取聊天记忆或将屏幕内容作为长期记忆。[偏好机制](docs/LOCAL_FIRST_MEMORY.md)。
- **标准化接入**：不同 Agent 可以复用标注、人工交接和结果反馈流程。[宿主接入说明](docs/HARNESS_PLUGINS.md)。

**示例指令**

> 在当前应用里找到「每日提醒」，用 HandoffGlass 圈出开关。我打开后，请检查它是否已开启。

## 开发环境与反馈

主要开发和测试环境为 Apple 芯片 Mac 上的 Codex。欢迎提交在 Windows 或其他 Agent 环境中的使用反馈。

通过 [Issues](https://github.com/BurntRoses/handoffglass/issues) 报告问题或提出建议，也欢迎提交 [Pull Request](https://github.com/BurntRoses/handoffglass/pulls)。报告问题时，请注明操作系统、Agent 和复现步骤。

[使用文档](docs/INDEX.md) · [构建与升级](docs/COMMUNITY_RELEASE.md)

## 许可

HandoffGlass 采用 [PolyForm Noncommercial 1.0.0](LICENSE)。可以按许可证免费进行非商业使用、修改和再分发。再分发须保留许可证及版权声明。商业使用需要权利人另行许可。
