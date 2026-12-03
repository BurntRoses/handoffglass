<div align="center">

<img src="assets/brandmark.svg" alt="HandoffGlass" width="76" height="76" />

# HandoffGlass

**A visual handoff layer between agents and people**

[**English**](README.md) · [简体中文](README.zh-CN.md)

</div>

When an agent needs you to complete a step in a desktop application, a text instruction alone can be difficult to follow. HandoffGlass lets the agent mark the actual control on your screen and show the next action beside it. After you respond, the agent can independently verify the result and continue.

It is a desktop-local visual handoff tool for existing agents, with native Codex integration and documented interfaces for other hosts.

![HandoffGlass outlines the Daily reminder switch and shows the confirmation card](assets/desktop-guidance-en.png)

*In a sample app, the agent circles the Daily reminder switch and asks you to turn it on.*

## Install in Codex

Copy this into a chat with your local Codex agent:

```text
Install HandoffGlass as a native plugin in my local Codex. Follow https://github.com/BurntRoses/handoffglass/blob/main/docs/INSTALL_AGENT.md, check the installation, and tell me how to verify the connection in a new chat.
```


The plugin runs on your desktop. You can open a new chat after installation to load its tools. See the [Codex setup guide](docs/CODEX_PLUGIN.md) for manual installation or [other supported hosts](docs/HARNESS_PLUGINS.md).

## Features

- **Quick annotations:** When a mark is enough, the agent can draw it while you keep using the app.
- **Follow-through:** Select “I completed this” so the agent can check the result in the app and continue. Select “I couldn’t find it” so it can look again and update the mark.
- **Adaptive colors:** HandoffGlass uses available background colors to choose a contrasting mark. Light and dark outlines keep its edges clear.
- **Human decision and verification:** A user-reported completion remains separate from independently verified application state; the agent can recheck the target before continuing.
- **Local preferences:** Save visual style, motion, language and density on your device. Preferences are user-managed, rather than inferred from screen contents or chat history. See [local memory](docs/LOCAL_FIRST_MEMORY.md).
- **Reusable integration:** Agents invoke standardized handoff tools instead of having to implement their own overlay and response flow. See [host integration](docs/HARNESS_PLUGINS.md).

**Example prompt**

> Find Daily reminder in the current app and use HandoffGlass to circle the switch. After I turn it on, check that it’s enabled.

## Development and feedback

HandoffGlass is primarily developed and tested with Codex on Apple silicon Macs. Feedback from Windows and other agent environments is welcome.

Report bugs and request features through [Issues](https://github.com/BurntRoses/handoffglass/issues). When reporting a bug, include the operating system, agent, and steps to reproduce it. Contributions are welcome via [pull requests](https://github.com/BurntRoses/handoffglass/pulls).

[Documentation](docs/INDEX.md) · [Builds and upgrades](docs/COMMUNITY_RELEASE.md)

## License

HandoffGlass uses [PolyForm Noncommercial 1.0.0](LICENSE). Noncommercial use, modification, and redistribution are free under the license. Redistribution requires retaining the license and copyright notice. Commercial use requires separate permission from the rights holders.
