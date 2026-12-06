<!-- Generated from readme/README_zh_Hans.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# Producer Dify 插件

> **独立插件已归档。** 新工作流请使用 [Ace Media and Tools](https://marketplace.dify.ai/plugin/acedatacloud/ace_media) 中的 Producer 工具。已有工作流可继续使用当前安装的版本。允许本地安装的工作区仍可下载[独立版 v0.0.4](https://github.com/AceDataCloud/ProducerDify/releases/tag/v0.0.4)。更换工具供应商前，请导出工作流副本并核对输入和输出。

在 Dify 中使用 Ace Data Cloud 的 Producer API。插件免费，API 需要自己的账号和服务权限，并按当前价格扣费。

## 安装与授权

1. 在 [Ace Data Cloud](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen) 开通服务并创建 API Token；使用前核对[当前模型与价格](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen)。
2. 市场安装请选择 [Ace Media and Tools](https://marketplace.dify.ai/plugin/acedatacloud/ace_media) 中的 Producer 工具。要试用独立插件，可从 [GitHub Releases](https://github.com/AceDataCloud/ProducerDify/releases)下载作者包，通过 **Plugins → Install → Local Package** 安装到测试工作区。
3. 在 Dify 的插件或工具页填写 Bearer Token（`acedata_bearer_token`）。凭据检查不会生成内容。授权使用只读任务查询。

## 为 Dify 复制应用 API Key

打开 [Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen)，登录后找到**通用应用**。如果卡片上没有 Key，先点击 **创建 API Key**，再点击 **API KEY** 右侧的复制按钮。确认密钥有权访问 **Producer**。如需为 Dify 单独设置用量或接口限制，可在**管理密钥**中设置。授权验证/查询需允许 `/producer/tasks`；生成媒体另需相应服务API权限并可能计费。

![Applications复制/管理密钥真实旧图，北京时间2026年10月9日](../_assets/tutorial/get-api-key-en.png)

![Applications创建对话框真实旧图，北京时间2026年10月9日](../_assets/tutorial/create-api-key-en.png)

将原始密钥粘贴到 Dify 的凭据字段，不加 Bearer，不放进提示词或导出的工作流。

## 工具与工作流

| Tool | API |
|---|---|
| `producer_generate_audios` | `POST /producer/audios` |
| `producer_generate_lyrics` | `POST /producer/lyrics` |
| `producer_upload_reference_audio` | `POST /producer/upload` |
| `producer_get_video` | `POST /producer/videos` |
| `producer_get_wav` | `POST /producer/wav` |
| `producer_task_retrieve` | `POST /producer/tasks` |
| `producer_tasks_retrieve_batch` | `POST /producer/tasks` |

完整 MCP 对照、参数别名和适用范围见 [CAPABILITIES.md](../CAPABILITIES.md)。复杂参数填写 JSON，示例见 [contract-examples.json](https://github.com/AceDataCloud/ProducerDify/blob/main/tests/contract-examples.json)；其中 example.org 链接须替换成自己的可访问媒体。

生成工作流连接 **开始 → 生成工具 → 查询任务 → 输出**。提交返回 `pending` 时，保存 `task_id`，并使用同一 ID 查询。`wait_seconds=0` 查询一次，1–240 表示最多等待相应秒数。仍在运行时继续查询原任务，不重新提交生成。请关闭生成节点的自动重试。

输出包含 `status`、`success`、`task_id`、`trace_id`、`media_urls`、`data` 和 `result`。只有任务最终完成才返回成功；预览链接不算完成。批量查询分别保留每个任务的状态。同步操作直接返回结果。删除或归档需要设置 `confirm=true`。插件不会执行模型返回的工具调用。

本版补充了当前服务接口的参数和操作；不同 MCP 函数可能合并为操作选项或结构化输入。图片接口固定返回 URL，流式接口使用 Dify 可处理的完整响应及异步任务查询。每个高级操作和模型是否已真实验证，以测试证据记录为准。

## Logo、隐私与费用

浅色和深色图标复用系统中已有的官方服务资产，未经重绘；来源和 SHA256 见 [branding-source.json](https://github.com/AceDataCloud/ProducerDify/blob/main/tests/branding-source.json)。

插件仅直接连接 `api.acedata.cloud`，把用户选择的文本、参数、参考媒体 URL 和任务 ID 发给 API，并向 Dify 返回结果。只提交已获授权的媒体。音色和自定义模型创建涉及对应的训练或克隆处理，须先核对素材权限和价格。详见 [隐私说明](../PRIVACY.md)。

使用记录以 Ace Data Cloud 的账单为准，单位为 Credits；USD = Credits × 当前套餐价格 / 额度。生成超时后先检查请求历史，避免重复扣费。插件没有自动付费重试或模型替换。

## 源码与验证

- 源码：https://github.com/AceDataCloud/ProducerDify
- 问题反馈：https://github.com/AceDataCloud/ProducerDify/issues
- 联系：dev@acedata.cloud

需要 Python 3.12。运行 `python -m pytest tests -q`、`ruff check .`、`ruff format --check .` 和 `dify plugin package .`。真实 Dify 截图与结果、未覆盖项见 tests 目录；单元测试通过不等于所有模型真实调用通过，市场上架和安装另行验收。

参数门槛按当前公开契约：普通生成需要prompt；自定义人声需要lyric；custom=true且instrumental=true时两者可省略；extend需要audio_id、正数continue_at，并提供歌词或instrumental=true。组合不满足时在发出网络请求前拒绝。本轮仅离线契约验证，不是音乐生成终态验收。
