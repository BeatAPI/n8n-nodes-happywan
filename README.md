# n8n-nodes-happywan (by BeatAPI)

[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/happywan-api)
[![n8n Community Node](https://img.shields.io/badge/n8n-Community%20Node-ff6d5a?style=flat-square)](https://github.com/BeatAPI/n8n-nodes-happywan)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)


Automate **HappyWan** (`happywan`) generation pipelines directly inside **n8n** with built-in `Idempotency-Key` protection, automatic polling, and a single BeatAPI Bearer credential.

## Build & Install in n8n

```bash
git clone https://github.com/BeatAPI/n8n-nodes-happywan.git
cd n8n-nodes-happywan
npm install && npm run build
```

Create your BeatAPI key at [beatapi.io/dashboard/api-keys](https://beatapi.io/dashboard/api-keys) and add a **BeatAPI API** credential in n8n.

## Verified Live BeatAPI Pricing

| Tier | BeatAPI Rate | Notes |
| --- | --- | --- |
| `480p` | **$0.0353** / second | $0.2824 per 8s clip (20% off Alibaba list) |
| `720p` | **$0.0706** / second | $0.5648 per 8s clip (20% off Alibaba list) |
| `1080p` | **$0.1412** / second | $1.1296 per 8s clip (20% off Alibaba list) |

## Related BeatAPI Projects

- **Live BeatAPI Model Page:** [beatapi.io/happywan-api](https://beatapi.io/happywan-api)
- **150+ HappyWan Prompts Gallery:** [beatapi.io/happywan-prompts](https://beatapi.io/happywan-prompts)
- **BeatAPI/awesome-happywan-prompts:** [github.com/BeatAPI/awesome-happywan-prompts](https://github.com/BeatAPI/awesome-happywan-prompts)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/happywan-mcp](https://github.com/BeatAPI/happywan-mcp)
- **ComfyUI Custom Nodes:** [BeatAPI/happywan-comfyui](https://github.com/BeatAPI/happywan-comfyui)
- **Python / Node / cURL Starter Kit:** [BeatAPI/happywan-api](https://github.com/BeatAPI/happywan-api)
- **BeatAPI CLI & SDK:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
