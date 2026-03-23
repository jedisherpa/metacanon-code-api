# metacanon-code-api

API service for:
- live source snippets from `metacanon-core` (3D website code panel)
- runtime control endpoints backed by the local `ffi-node` bridge

## Endpoints

- `GET /api/v1/manifest`
- `GET /api/v1/snippet/:id`
- `GET /api/v1/runtime/healthz`
- `GET /api/v1/runtime/compute/options`
- `POST /api/v1/runtime/compute/global-provider`
- `POST /api/v1/runtime/compute/priority`
- `POST /api/v1/runtime/providers/:providerId/config`
- `POST /api/v1/runtime/genesis/invoke`
- `POST /api/v1/runtime/actions/validate`
- `POST /api/v1/runtime/sub-spheres`
- `GET /api/v1/runtime/sub-spheres`
- `GET /api/v1/runtime/sub-spheres/:subSphereId`
- `POST /api/v1/runtime/sub-spheres/:subSphereId/pause`
- `POST /api/v1/runtime/sub-spheres/:subSphereId/dissolve`
- `POST /api/v1/runtime/sub-spheres/:subSphereId/query`
- `GET /api/v1/runtime/communications/status`
- `POST /api/v1/runtime/communications/telegram`
- `POST /api/v1/runtime/communications/discord`
- `POST /api/v1/runtime/communications/agents/bind`
- `POST /api/v1/runtime/communications/sub-spheres/prism/bind`
- `POST /api/v1/runtime/communications/agents/message`
- `POST /api/v1/runtime/communications/sub-spheres/message`
- `GET /api/v1/runtime/bridge/state`

## Run

```bash
npm install
npm run dev
```

## Required Environment Variables

- `GITHUB_TOKEN` (read-only)
- `GITHUB_OWNER`
- `GITHUB_REPO` (default: `metacanon-core`)
- `GITHUB_REF` (default: `main`)
- `PORT` (default: `8787`)
- `METACANON_FFI_NODE_PATH` (optional, default: `../ffi-node/commands.js`)
- `CONTROL_API_KEY` (optional; if set, runtime control routes require `x-metacanon-key` or `Authorization: Bearer ...`)

## Mapping File

- `code-map.yaml`

## Runtime Control Quick Test

```bash
curl -sS http://localhost:8787/api/v1/runtime/healthz
curl -sS http://localhost:8787/api/v1/runtime/compute/options
curl -sS -X POST http://localhost:8787/api/v1/runtime/compute/global-provider \
  -H 'content-type: application/json' \
  --data '{"provider_id":"qwen_local"}'
```
