# How update status is determined

1. Portainer's own per-container image status (`updated` / `outdated`) when its endpoint responds. The route isn't in the public docs for CE, so the app probes `/api/docker/{eid}/containers/{cid}/image_status` and `/api/endpoints/{eid}/docker/containers/{cid}/image_status` and uses whichever answers. The startup log says which, or that none did.
2. Otherwise (endpoint missing, or status `skipped`/`error`/`processing`/`preparing`), the local image's `RepoDigests` (read through Portainer) are compared to the registry's manifest digest (anonymous HEAD request, so Docker Hub pulls aren't consumed).

Shown as **unknown, with a reason** when: registry rate-limited (HTTP 429, that registry is then skipped until `Retry-After`), private image needing credentials, locally built image, image pinned by digest, or untagged image ID.

Offline environments appear as a banner; their last known rows are kept and the rest of the page is unaffected. Kubernetes environments are skipped.
