# OpenAI-Compatible Images API

This skill works with any backend that implements the OpenAI Images API at `POST /v1/images/generations`.

## API Contract

```python
import json, base64, requests

resp = requests.post(
    f"{base_url}/v1/images/generations",
    headers={
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json"
    },
    json={
        "model": "your-model-name",   # any image model your provider supports
        "prompt": "...",              # <4000 chars recommended
        "n": 1,
        "size": "1024x1536"           # portrait for brochures
    },
    timeout=300
)

if resp.status_code == 200:
    data = resp.json()
    # Response format varies by provider:
    #   data["data"][0]["b64_json"]  - base64-encoded PNG
    #   data["data"][0]["url"]       - hosted image URL
    # Check which one your backend returns.
    img_bytes = base64.b64decode(data["data"][0].get("b64_json", ""))
```

## Backend Compatibility Notes

### Common Variations

| Behavior | Some providers do this | What to do |
|----------|----------------------|------------|
| `response_format` | Reject `b64_json` parameter | Omit it; b64_json often returns anyway |
| Model name suffixes | `-medium`, `-preview` not recognized | Check with `GET /v1/models` first |
| Output format | Only return `url`, no `b64_json` | Download the URL instead |
| `size` values | Only accept specific dimensions | `1024x1536` or `1024x1024` are safest |
| Prompt length | Disconnect above ~4000 chars | Keep prompts concise |

### Model Discovery

Always verify available models before generating:

```python
resp = requests.get(
    f"{base_url}/v1/models",
    headers={"Authorization": f"Bearer {api_key}"}
)
models = [m["id"] for m in resp.json()["data"]]
# Filter for image-capable models — names vary by provider
print(models)
```
