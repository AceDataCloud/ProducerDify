<!-- Generated from README.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# Producer for Dify

> **Archived standalone plugin.** For new workflows, use the Producer tools in [Ace Media and Tools](https://marketplace.dify.ai/plugin/acedatacloud/ace_media). Existing workflows can keep their current installation. The standalone [v0.0.4 package](https://github.com/AceDataCloud/ProducerDify/releases/tag/v0.0.4) remains available for workspaces that allow local installation. Export a copy of each workflow and check its inputs and outputs before switching providers.

Use the Ace Data Cloud Producer APIs in Dify workflows. Maintained by Ace Data Cloud. The plugin is free; API calls require your own authorized account and use the current service pricing.

## Setup

1. Activate the service at [Ace Data Cloud](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen), check [current pricing](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen), and create an API token with the required service access.
2. Install the Producer tools from [Ace Media and Tools](https://marketplace.dify.ai/plugin/acedatacloud/ace_media) on Dify Marketplace. For the independent plugin, download an author package from [GitHub Releases](https://github.com/AceDataCloud/ProducerDify/releases) and use **Plugins → Install → Local Package** in a test workspace.
3. In Dify's **Plugins / Tools** page, authorize this provider with **Bearer Token** (`acedata_bearer_token`). Do not include credentials in prompts or exported workflows. Credential validation never generates media. Authorization performs a read-only task query.

### Copy your application API key for Dify

Open [Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen), register/sign in if needed, and find **General Application**. If the card shows no key, select **Create API Key** first. Copy the application key beside **API KEY** and check its access to **Producer**. To set separate limits for Dify, use **Manage Keys**. Use an application key for these tools. For validation/retrieval, permit `/producer/tasks`; generating media needs the explicitly selected service APIs and may be charged.

![Applications copy and key-management guide, October9 2026 UTC+8](../_assets/tutorial/get-api-key-en.png)

![Applications Create dialog guide, October9 2026 UTC+8](../_assets/tutorial/create-api-key-en.png)

Paste the raw key into the Dify credential field. Keep it out of prompts and exported workflows.

## Tools

| Tool | API |
|---|---|
| `producer_generate_audios` | `POST /producer/audios` |
| `producer_generate_lyrics` | `POST /producer/lyrics` |
| `producer_upload_reference_audio` | `POST /producer/upload` |
| `producer_get_video` | `POST /producer/videos` |
| `producer_get_wav` | `POST /producer/wav` |
| `producer_task_retrieve` | `POST /producer/tasks` |
| `producer_tasks_retrieve_batch` | `POST /producer/tasks` |

See [CAPABILITIES.md](../CAPABILITIES.md) for the current MCP comparison and parameter equivalents. All exposed inputs follow the current published API; model combinations and availability still depend on the service.

Custom music follows the published conditional contract: standard generation needs a prompt; custom vocals need lyrics; custom instrumental mode can omit both; extension needs an existing audio ID, a positive continue_at and lyrics or instrumental=true. Invalid combinations are rejected before network submission.

## Run a workflow

For generation, use **Start → generation tool → task retrieval → Output**. Fill the prompt/text and model, and enter arrays/objects as JSON. Optional values can be left empty. The example requests in [tests/contract-examples.json](https://github.com/AceDataCloud/ProducerDify/blob/main/tests/contract-examples.json) show valid shapes; example.org URLs are placeholders that must be replaced with your own accessible media.

A submission can return `status=pending` with `task_id`. Save that ID, then use the retrieval tool with `wait_seconds=0` to read once, or 1–240 for a bounded wait. If still pending, query the same task again. Disable automatic retries on generation nodes. No paid request is automatically retried and no substitute model is selected.

`status`, `success`, `task_id`, `trace_id`, `media_urls`, `data`, and `result` are available as Dify variables. Only a terminal successful result has `success=true`; intermediate previews remain pending. Batch queries preserve the state of each item. Terminal task failures raise a tool error. Synchronous search, text and management results are returned directly in `data`/`result`. The plugin does not execute model-generated tools.

The table maps service operations to Dify tools. Different MCP helper functions may use the same action selector or structured JSON input.

Task/query calls retry transport failures at most twice. Generation has one attempt and a 10-second connect / 60-second read timeout. After a timeout, inspect [request history](https://platform.acedata.cloud/console/usages?utm_source=github&utm_medium=referral&utm_campaign=evergreen) before resubmitting; the accepted task may still be running. Delete/archive operations require `confirm=true`.

## Branding and privacy

The plugin uses the exact existing system asset recorded in [branding provenance](https://github.com/AceDataCloud/ProducerDify/blob/main/tests/branding-source.json), for both light and dark icons. No logo was generated or redrawn. Asset SHA256: `12f6d7e4d33adb6abb4c7805206599ebd1dd9bd74ed74c01f3d4478b189d433e`.

Requests go directly to `https://api.acedata.cloud`. The plugin passes reference URLs to that API and returns media links; it does not fetch arbitrary reference URLs. Dify may fetch/render output links under its own policies. Never submit media you lack permission to process. See [PRIVACY.md](../PRIVACY.md).

API charges are recorded in Credits in your Ace Data Cloud account. Check the actual usage ledger; Dify execution counts are not a billing ledger. USD = Credits × your current package price / amount.

## Development and evidence

Python 3.12 is required. Install `requirements.txt`, then run:

```sh
python -m pytest tests -q
ruff check .
ruff format --check .
dify plugin package .
```

The dated October8 failures above remain historical observations; publication of a schema/model does not prove service recovery. Source contracts, MCP mappings, brand provenance and offline cases are in `tests/`. Recorded real Dify results state their exact coverage; they do not establish all models/options or Dify Cloud/Marketplace installation. See [tests/README.md](https://github.com/AceDataCloud/ProducerDify/blob/main/tests/README.md).

- Source: https://github.com/AceDataCloud/ProducerDify
- Issues: https://github.com/AceDataCloud/ProducerDify/issues
- Contact: dev@acedata.cloud
- License: MIT
- [Simplified Chinese](README_zh_Hans.md)
