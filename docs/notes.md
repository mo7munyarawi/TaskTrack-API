# Technical Notes - OS Assignment 2

## 1. Biggest Docker Problem & Solution
- **The Problem:** Initially, when building the Docker image using a standard single-stage Python base image, the image size was relatively large, and managing file permissions inside the container caused minor configuration warnings.
- **The Solution:** I implemented a **Multi-stage build** (Bonus C). The first stage (`builder`) installs dependencies, and the second lightweight stage (`runner`) copies *only* the compiled dependencies. This reduced the final image size and kept the runtime environment secure.

## 2. Most Important Git/GitHub Lesson Learned
- **Professional Workflow & Semantic Commits:** I learned the importance of atomic commits using standardized prefixes (`feat:`, `docker:`, `docs:`, `fix:`). Separating infrastructure setup from application code makes reviews transparent and reflects a true professional workflow.
- ---

## Technical Notes - OS Assignment 3 (VPS Deployment)

### Challenges Encountered & Resolutions
- **Brackets in `git clone` URL:** Pasting `[https://github.com/mo7munyarawi/TaskTrack-API.git]` triggered `fatal: protocol '[https' is not supported` and left a stray `TaskTrack-API.git]` directory. Removed it with `rm -rf "TaskTrack-API.git]"` and re-ran `git clone` cleanly.
- **Docker socket permission denied:** Running `docker compose` as `laborant` returned `permission denied` on `/var/run/docker.sock`. Verified the running stack via `sudo docker compose ps && sudo docker compose logs --tail=20`.
- **Obsolete `version` warning:** Docker Compose v5.8.1 warned that the `version` attribute in `docker-compose.yml` is obsolete; the build and health checks still succeeded (`Up`, `healthy`).
- **Ephemeral sandbox environment:** Deployed on iximiuz Labs Ubuntu 26.04 Playground (`0.0.0.0:5000` mapped to container port `5000`), so verification screenshots and notes were captured before session expiry.
