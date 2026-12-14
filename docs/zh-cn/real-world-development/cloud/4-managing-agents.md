---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云端智能体分别处理了三个任务，以改进用户体验并添加功能。云端智能体会自主异步工作，但监控任务进展仍然很重要。

你可以使用多种工具管理分配给云端智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有存在未关闭拉取请求（PR）的智能体任务，了解智能体执行的操作，甚至引导进行中的会话。

本课将：

- 使用智能体页面监控云端智能体任务。
- 在会话进行期间引导智能体，请求添加其他功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也可以顺便添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，此时增加浅色模式很合理。你将引导智能体，同时实现浅色模式和高对比度模式。

## 查看 Copilot 云端智能体任务

查看当前分配给 Copilot 云端智能体的所有任务的状态。

1. 转到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。这里应显示你分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择其中一个正在运行的任务，查看 Copilot 已执行的操作，包括：
    - 从存储库检出代码。
    - 创建供 Copilot 使用的环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各项操作。

> [!NOTE]
> 具体步骤会因 Copilot 当前的工作状态和执行方式而异。

4. 同时留意右侧的拉取请求（PR）区域。在这里可以查看 PR 和更改的文件，以便进一步监控。

## 引导云端智能体

查看正在运行的任务后，让 Copilot 在实现高对比度模式时也添加浅色模式切换开关。

1. 选择用于添加高对比度模式的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 监控会话几分钟，直到设置完成并开始执行任务。出现与以下示例类似的消息时，就表示已开始。
3. 在 **Copilot 工作期间引导活动会话** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云端智能体任务截图，突出显示 Copilot 工作期间引导活动会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 执行任务

和之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，再将新请求纳入工作流程。

此过程可能需要几分钟。等待期间，可以稍作休息，并回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云端智能体任务的中心位置。在任务控制中心，可以跟踪所有正在进行和已完成的任务、审查处理过程，并重定向正在运行的任务以调整范围或提供更多指导。

你了解了以下概念：

- 使用任务控制中心和智能体页面监控云端智能体任务。
- 重定向正在进行的会话，请求添加其他功能。

Copilot 正在完成功能实现。接下来，你将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
