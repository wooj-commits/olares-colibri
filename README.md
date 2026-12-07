# olares-colibri

[colibri](https://github.com/JustVugg/colibri) (Apache-2.0) packaged as a native
Olares app for an Olares One (RTX 5090 Laptop 24 GB, 96 GB RAM, NVMe), serving
**Qwen3.8-Flash-Next** as the unsloth UD-IQ2_XS GGUF (`qwen38-flash-next-iq2xs`,
~80 GB). The official FP8 checkpoint (`qwen38-flash-next`, ~186 GB) remains
selectable.

- Image: `ghcr.io/wooj-commits/olares-colibri:<version>`: CUDA 12.8, colibri
  `qwen38` engine built with `CUDA=1 CUDA_ARCH=portable` (sm_80..sm_120).
- Chart: `chart/colibri` → `dist/colibri-<version>.tgz` (also attached to each
  GitHub release). Install with Market → My Olares → Upload custom app package.

## What happens on first start

1. The pod downloads the model into appData (`.../models/<model id>`) with
   colibri's own resumable, sha256-checked downloader. The container log prints a
   progress line every 15 s; the Colibri entrance shows a status page meanwhile.
2. Then it runs `coli web` (API on :8000, chat UI on :8790) with `--gpu 0
   --vram 21 --ram 54`.

Uninstalling the app deletes appData, which includes the downloaded model.

## Settings (Olares app env)

| Env | Default | Meaning |
|---|---|---|
| `COLI_MODEL_ID` | `qwen38-flash-next-iq2xs` | or `qwen38-flash-next` (official FP8, 186 GB, much slower) / `-iq3` (unsloth GGUF, 88 GB) |
| `COLI_RAM` | 54 | expert-cache RAM budget, GB |
| `COLI_VRAM` | 21 | `--vram`, GB |
| `COLI_CTX` | auto | context tokens |
| `COLI_EXTRA_ARGS` | | extra `coli web` flags |
| `COLI_API_KEY` | | optional bearer key on the API. When empty, the chart sets `COLI_ALLOW_INSECURE_BIND=1` so `coli web` can bind `0.0.0.0` behind the private Olares entrances. If you set a key, that flag is not set and the API requires the bearer token. |

## Calling the API

Engineer-facing contract, endpoints, examples, and how (and how not) to reach
this deployment from another app: **[docs/API.md](docs/API.md)**.

Both entrances are `private` (Olares login). From a browser session or from a
device on LarePass VPN:

```sh
curl https://<colibriapi-entrance>.woojinc1205.olares.com/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen38-flash-next-iq2xs","messages":[{"role":"user","content":"Hi"}]}'
```

Clients that still send the old id `qwen38-flash-next` get HTTP 404
`model_not_found`. Measured on this host with streaming and
`enable_thinking: false`: first token in about 2 s on a unique ~1,700-token
prompt, then about 67 tok/s generating after warmup and about 75–88 tok/s once
warm (previously ~10 prompt tok/s and ~5.1 tok/s generating on the 186 GB FP8
model).

`GET /v1/models`, streaming (`"stream": true`), tools, images, and
`reasoning_effort` (`low|medium|high|xhigh`) or `enable_thinking: false` are supported.
