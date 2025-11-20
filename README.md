# Google Tag Manager Server-Side (Docker Compose)

This repository provides a ready-to-run `docker-compose.yml` for the Google Tag Manager server-side image (`gcr.io/cloud-tagging-10302018/gtm-cloud-image`). It launches two services:
- `tagging`: The server-side tagging endpoint.
- `preview`: The preview server GTM uses during debugging.

Both services share the same GTM container configuration string and include baked-in health checks.

## Prerequisites
- Docker and Docker Compose available on the host.
- Your GTM server container configuration string (download from GTM UI) to set as `GTM_CONTAINER_CONFIG`.

## Quick start (local)
```bash
export GTM_CONTAINER_CONFIG="<your GTM container config string>"
docker compose up -d
```
- Tagging server will listen on port 8080 (internal). Preview server listens on port 8080 (internal) under the `preview` service.
- The tagging container is pointed at the preview service via `PREVIEW_SERVER_URL=http://preview:8080`.

## Health checks
Each container runs `/app/health_checker_bin.js` via the included `HEALTHCHECK` to surface status to Docker/Coolify.

## Using with Coolify
- Set the `GTM_CONTAINER_CONFIG` environment variable in Coolify (same value for both services).

## Environment variables
- `GTM_CONTAINER_CONFIG` (required): The full container config string from GTM.
- `RUN_AS_PREVIEW_SERVER`: `false` for tagging, `true` for preview (already set in compose).
- `PREVIEW_SERVER_URL`: URL the tagging server uses to reach the preview service (already set to `http://preview:8080`).
- `PORT`: Internal listen port (default `8080` for both).

## Stopping and cleaning up
```bash
docker compose down
```

## Notes
- Image tag defaults to `stable`. Pin a specific tag by editing `docker-compose.yml` if desired.
- The compose file uses `expose` so traffic routing can be handled externally (e.g., by Coolify, a proxy, or an LB).
