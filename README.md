# Pi Session Name Early

这是我们基于 [pi-archimedes](https://github.com/danielcherubini/pi-archimedes) v2.11.2 的 `session-name` 插件维护的修改版。**首条消息提交后就开始后台命名，不等第一轮回答结束。**

本仓只分发命名插件，不是上游整套插件的安装入口。

## 我们改了什么

- **提前命名**：从 `agent_end` 改为用户消息进入 `before_agent_start` 时触发，只使用首条用户文本（支持 `/skill:` 与 prompt 模板展开后的正文，并将用户附加参数置顶防截断），不需要助手回答，也不等待命名请求完成才开始主任务。
- **独立安装**：命名代码、配置和日志助手都来自本仓，不再依赖上游 Archimedes npm 包，也不加载其他 UI 插件。
- **补齐请求保护**：同一时间只发起一个命名请求；关闭、重载或切换会话时取消请求，防止旧结果影响新会话；保留已有名字和手动命名优先的行为。
- **保持原生外观**：运行中仍由 Pi 管理标题，保留原生 `π` 标识和运行转圈，不额外添加忙闲字符。
- **退出恢复标题**：支持标题栈的终端会保存并恢复进入 Pi 前的 tab/window title；Windows Terminal 则在退出时恢复终端配置的初始标题。`/reload`、新建或切换会话不会提前恢复标题。

标题在后台模型返回后出现，不保证一定早于主回答完成。

## 安装我们的版本

需要先安装 Pi；已验证 Pi 1.4.0 / 1.5.2，要求 Node.js ≥ 22.19.0。如果正在使用旧的自动命名插件，先按下方迁移说明停用旧版，避免重复命名。

在终端执行：

```sh
pi install git:github.com/TallMessiWu/pi-archimedes@session-name-early
```

然后完整退出并重启 Pi。新建未命名会话并提交首条文本，即可触发后台命名。仅 `/reload` 可以加载命名功能，但标题恢复功能需要完整重启后生效。

标题恢复仅在交互式 TTY 中启用，不影响 RPC、JSON 或 print 输出：

- **支持 xterm 标题栈的终端**：启动时保存原标题，退出时恢复。
- **Windows Terminal（含 WSL）**：它不支持标题栈；插件通过 `WT_SESSION` 识别，在退出时发送空标题，让终端恢复其保留的初始标题（通常是配置的 `tabTitle` 或 profile 名称）。不读取 Windows 配置、不启动 PowerShell；这不是对 Shell 临时改过的标题进行精确保存。

其他不支持标题栈的终端、tmux 等中间层，或 `kill -9` 等无法执行退出清理的情况，都不保证恢复。

### 从旧版迁移

如果装过原 npm 插件，先卸载它，再执行上面的 Git 安装命令：

```sh
pi remove npm:@pi-archimedes/session-name
```

若旧的 `~/.pi/agent/extensions/session-name-early/` 本地补丁仍存在，安装成功后移除它，再 `/reload`；已删除则跳过。使用上游整套插件的用户只需停用其中的 Session Name，不必卸载其他组件。

## 更新与卸载

```sh
# 更新我们的版本，完成后完整退出并重启 Pi
pi update git:github.com/TallMessiWu/pi-archimedes@session-name-early

# 卸载我们的版本
pi remove git:github.com/TallMessiWu/pi-archimedes@session-name-early
```

## 配置与费用

沿用 `~/.pi/agent/settings.json` 中的 `archimedes.sessionName` 配置，无需迁移。默认使用当前模型和 `minimal` 推理级别；可通过 `model` 指定较便宜的命名模型。

命名是独立且可能计费的模型调用，**不计入主 footer totals**。

---

`session-name-early` 是默认展示及分发分支；`main` 仅保留上游镜像。开发和提交约定见 [AGENTS.md](AGENTS.md)。保留上游署名与 [MIT 许可证](LICENSE)。
