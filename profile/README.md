# Corent

Corent is the orchestration layer for AI: one API for image, video, text and voice. It picks the model for each request, switches to another when one fails, and returns the exact cost with every result.

- **1000+ models from 50+ labs, through one key.** Pin a model by name and get exactly that one, or leave it out and let the router choose.
- **A price limit on any request.** Set the most a request may cost, and it is refused before anything is spent if no model can do it for that.
- **Made for AI agents too.** Connect Claude, ChatGPT or your own agent, with a spending limit the API itself enforces.
- **Private AI for companies.** An AI on a company's own data, using open models, that the company owns.

## Start

Python

```bash
pip install corent
```

JavaScript and TypeScript

```bash
npm install corent-sdk
```

AI assistants: add this address as a connector and sign in.

```
https://mcp.corent.tech/mcp
```

```python
from corent import Corent

client = Corent("co_live_...")  # your key from corent.tech
image = client.images.generate("a lighthouse at dusk", max_cost_cents=20)
print(image.url, image.cost_cents)
```

## Projects

| | |
|---|---|
| [corent-js](https://github.com/corent-inc/corent-js) | The JavaScript and TypeScript SDK |
| [corent-python](https://github.com/corent-inc/corent-python) | The Python SDK |
| [corent-mcp](https://github.com/corent-inc/corent-mcp) | The connector for Claude, ChatGPT, Cursor and Codex |
| [corent-examples](https://github.com/corent-inc/corent-examples) | Small programs to copy and run |
| [skills](https://github.com/corent-inc/skills) | Skills that teach coding agents to use Corent |
| [docs](https://github.com/corent-inc/docs) | The guides and the OpenAPI file |

## Links

[Website](https://corent.tech) · [Docs](https://corent.tech/docs) · [Models](https://corent.tech/models) · [Pricing](https://corent.tech/pricing) · [Connect an assistant](https://corent.tech/docs/agents) · [Private AI](https://corent.tech/private-ai) · [Questions about AI, answered](https://corent.tech/questions) · [Hugging Face](https://huggingface.co/corent-ai)

Corent, Inc. is a Delaware corporation.
