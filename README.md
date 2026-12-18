# IPAM Cleanup Hello World

Small web app that serves `hello world` in an nginx container.

## Build and publish

Pushing to `main` runs the GitHub Actions workflow and publishes these images:

- `ghcr.io/pinzgauner/ipam-cleanup:latest`
- `ghcr.io/pinzgauner/ipam-cleanup:<commit-sha>`

The image supports `linux/amd64` and `linux/arm64`.

## Install on Synology

### Container Manager, project setup

1. Open **Container Manager**.
2. Open **Project** and create a project.
3. Upload or paste `compose.yaml`.
4. Build/start the project.

The app will be available at `http://SYNOLOGY-IP:8080`.

### Container Manager, manual setup

1. Open **Container Manager** > **Registry**.
2. Select **Add** and enter `ghcr.io/pinzgauner/ipam-cleanup:latest`.
3. Download the image.
4. Open **Container** > **Create**.
5. Select `ghcr.io/pinzgauner/ipam-cleanup:latest`.
6. Name the container `ipam-cleanup`.
7. Add a port mapping:
   - Local port: `8080`
   - Container port: `80`
   - Protocol: `TCP`
8. Set restart policy to **Always**.
9. Start the container.

For a private GHCR package, add a Registry login in Container Manager:

- Registry: `ghcr.io`
- Username: a GitHub username
- Password: a GitHub personal access token with `read:packages`

If the package is public, no GHCR login is required.
