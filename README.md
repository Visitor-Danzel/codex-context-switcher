# Codex Context Switcher

中文 | [English](README.en.md)

**v2.3.1** · [下载 macOS 应用（Apple 芯片）](https://github.com/Visitor-Danzel/codex-context-switcher/releases/download/v2.3.1/codex-context-switcher-2.3.1-macos-arm64.zip) · [下载源码 ZIP](https://github.com/Visitor-Danzel/codex-context-switcher/releases/download/v2.3.1/codex-context-switcher-2.3.1-source.zip) · [快速使用说明（发布页）](https://github.com/Visitor-Danzel/codex-context-switcher/releases/tag/v2.3.1)

请到 [v2.3.1 发布页](https://github.com/Visitor-Danzel/codex-context-switcher/releases/tag/v2.3.1)查看哪两步尚未实测。

**给每个 Codex 模型单独选择默认或最大上下文。** 例如，只把 GPT‑6.2 Sol 调到最大，让 GPT‑6.3 Astra 继续使用随附默认值。用同一个窗口组合这些选择，重开 Codex 后，新聊天按所选模型使用对应的容量。

**2.3.1 · macOS · 中文 / English**

## 逐模型开关有什么区别

| | 官方通用容量设置 | Context Switcher |
| --- | --- | --- |
| 容量选择 | `model_context_window` 为当前配置提供一个容量值 | 在同一份清单里给不同模型分别选默认或最大 |
| 模型资料来源 | 仅设置容量时，Codex 照常发现模型 | Codex 使用工具生成的本地模型清单 |
| 操作 | 编辑配置文件或使用 CLI 覆盖 | 在界面查看每个模型的默认值和最大值，确认后保存，支持撤销和恢复默认 |

本工具使用官方 `model_catalog_json`。构建时从已安装的官方 CLI 获取完整随附清单，保存时只改所选模型的 `context_window`，保留其余条目、顺序和模型资料。**启用后，模型列表和可选推理强度由该清单提供。** 它会取代原生在线模型发现，随附清单中的模型也仍受账户访问权限限制。

Codex 更新后请重新构建，工具会按本机版本读取清单和容量。2.3.1 在替换旧构建前验证模型条目及容量，遇到不兼容的清单会保留旧程序。仅在服务器上线的新模型可能尚未进入随附清单。需要原生实时发现时，请使用“恢复默认”。

## 构建和使用

需要 macOS 13+、Xcode Command Line Tools 和 Python 3.11+。本次在 arm64 macOS 27.3.1、桌面版 26.1218.51550（48034）和内置 CLI `0.180.0-alpha.5.1` 上验证。桌面应用位于 `/Applications/ChatGPT.app`。本次随附清单包含 GPT‑6.3 Astra、GPT‑6.2 Sol 和 GPT‑6.2 Astra。

```sh
sh scripts/build-context-repair-candidate.sh
open "build/legacy-context-repair-candidate/Codex Context Switcher.app"
```

1. 在工具中分别勾选需要最大上下文的模型，其余使用随附默认值。
2. 完全退出 Codex / ChatGPT 桌面客户端及官方 CLI，关闭配置编辑器。
3. 点击“保存”，阅读影响说明，确认退出及独占编辑条件。
4. 重新打开 Codex，使用新聊天，并从原生上下文圆环查看实际容量。

本版不保证下一条提示词会让已有聊天重新加载容量；以重启后的新聊天为验证路径。工具重启后会重新读取真实配置，不靠上次窗口的勾选猜测状态。已保存配置与聊天实际采用分开说明，工具不会自动读取聊天证明生效。

“恢复默认”移除本工具的清单覆盖，**同时取消本工具提供的容量设置**，重新交由 Codex 发现模型。“撤销上次保存”恢复之前的配置，可能恢复较旧清单；清单已修改或缺失时停止。正常升级保留仍可扩展模型的勾选；已移除或不再可扩展的旧选择会在界面及保存确认中明确列出，不会默默沿用。

## 保存保护与限制

只编辑用户 `~/.codex/config.toml` 的根级 `model_catalog_json`；生成的清单和事务备份在 `~/Library/Application Support/CodexContextSwitcher`。其他配置按原字节保留。本工具不修改或重签原生程序，不处理聊天数据库、认证文件、钥匙串、路由、额度或个人事务。配置工作进程禁止联网。

保存要求进程已退出、预览确认仍有效、客户端和来源身份未变化、配置未被外部改动。保留私有备份；中断后先检查结果，不自动回滚或覆盖。配置路径异常、未知第三方清单或其他容量配置冲突时停止。保存期间仍须避免其他程序同时编辑配置；工具不能阻止所有外部编辑者。

退出工具不会自动撤回设置。恢复默认、撤销和重建均不会自动执行。更新工具也不会替用户静默保存真实配置。

## 验证

```sh
sh scripts/test-maximum-context.sh
```

2.3.1 使用隔离资料验证新版官方 CLI 加载清单、独立切换、重启读取、撤销及恢复默认。2.3.0 此前在真实桌面聊天中验证过 GPT‑6.1 Sol 和 GPT‑6 Luna 的容量显示。本次验证范围与历史版本记录见 [验收范围](ACCEPTANCE.md)。

<img src="AppIcon.png" width="128" height="128" alt="应用图标">

## 官方依据及许可

[模型清单配置](https://learn.chatgpt.com/docs/model-catalogs) · [容量配置](https://learn.chatgpt.com/docs/config-file/config-reference)

[MIT 许可证](LICENSE)。允许使用、修改、分发及商用，须保留版权和许可声明。自动路由、额度及其他产品功能不在本版范围。
