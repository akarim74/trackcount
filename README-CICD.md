# TrackCount — Automated Docker Image Build and Delivery

An extension of the TrackCount multi-container application using GitHub Actions to automate the build and publication of its Flask container image to Docker Hub.

[Docker Hub repository](https://hub.docker.com/r/akarim74/trackcount)

## 1. Project Overview

Previously, TrackCount built its Flask image locally through Docker Compose. This implementation moves that responsibility into an automated pipeline. Every push triggers a build and publishes the resulting image to Docker Hub. Docker Compose then consumes the published image in a local deployment.

### Objectives

- Automate image builds and publication without manually pushing images.
- Authenticate securely using a Docker Hub personal access token.
- Select the correct Dockerfile explicitly.
- Tag images for convenience and commit-level traceability.
- Verify that the published image can be pulled and used by the application.

### Technology stack

| Technology | Responsibility |
|---|---|
| GitHub Actions | Workflow automation |
| Docker Buildx | Container image build |
| Docker Hub | Image registry |
| Docker Compose | Local multi-container deployment |
| Flask | Application logic |
| NGINX | Reverse proxy and load balancer |
| Redis | Shared counter storage |
| WSL / Docker Desktop | Local testing environment |

## 2. Architecture

```mermaid
flowchart TD
    A[Git push] --> B[GitHub Actions runner]
    B --> C[Checkout repository]
    C --> D[Authenticate with Docker Hub]
    D --> E[Set up Docker Buildx]
    E --> F[Build Flask image]
    F --> G[Publish latest and commit SHA tags]
    G --> H[Docker Hub]
    H -. Pull published image .-> F1
    H -. Pull published image .-> F2
    H -. Pull published image .-> F3
    subgraph Local[Local Docker Compose deployment]
      U[Browser port 8080] --> N[NGINX]
      N --> F1[Flask replica 1]
      N --> F2[Flask replica 2]
      N --> F3[Flask replica 3]
      F1 --> R[Redis]
      F2 --> R
      F3 --> R
      R --> V[(redis-data volume)]
    end
```

The pipeline publishes one Flask image under two tags. The intended local architecture runs three replicas of that image behind NGINX, sharing Redis. Publication is automated; starting the Compose stack remains manual.

## 3. Implementation

### 3.1 Identify the image to publish

NGINX uses an existing official image. Redis uses a local Dockerfile containing only `FROM redis:8.10-alpine`; it does not require custom image publication. Flask contains the custom application and is the focus of this pipeline.

The repository root and Dockerfile locations were verified using:

```bash
git rev-parse --show-toplevel
find . -iname '*dockerfile*'
```

![Dockerfile discovery](assets/cicd/01-dockerfile-paths.png)

Two Dockerfiles exist at the root: `Dockerfile` and `flask-dockerfile`. Explicitly selecting the latter prevents accidentally building the Redis image.

### 3.2 Configure Docker Hub

A repository named `trackcount` was created under the `akarim74` namespace. A personal access token was configured with Read & Write permissions, without Delete permissions. This gives the workflow the access needed to publish images without granting unnecessary deletion rights.

![Docker Hub namespace before configuration](assets/cicd/02-dockerhub-namespace.png)

### 3.3 Configure GitHub authentication

Under **Settings → Secrets and variables → Actions**, configure:

| Type | Name | Value |
|---|---|---|
| Repository variable | `DOCKERHUB_USERNAME` | `akarim74` |
| Repository secret | `DOCKERHUB_TOKEN` | Docker Hub access token |

The username is non-sensitive configuration; the token is a secret. No token value is included in the workflow or documentation.

### 3.4 Implement the workflow

File: `.github/workflows/docker-hub-deploy.yml`

```yaml
name: TrackCount Docker CI/CD
on: [push]

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7

      - name: Login to Docker Hub
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Build and push
        uses: docker/build-push-action@v7
        with:
          context: .
          file: ./flask-dockerfile
          push: true
          tags: |
            ${{ vars.DOCKERHUB_USERNAME }}/trackcount:latest
            ${{ vars.DOCKERHUB_USERNAME }}/trackcount:${{ github.sha }}
```

| Step | Purpose |
|---|---|
| Checkout | Retrieve the repository on the runner |
| Login | Authenticate using the configured credentials |
| Buildx | Prepare Docker build tooling |
| Build and push | Build the Flask image and publish both tags |

AMD64 was sufficient for this project, so QEMU and multi-architecture builds were not included. The build context is the repository root (`.`), and `file` explicitly selects `flask-dockerfile`.

### 3.5 Image tagging strategy

- `akarim74/trackcount:latest` provides a convenient reference to the most recently published image using that tag.
- `akarim74/trackcount:<commit-sha>` associates the build with the Git commit that triggered it.

The YAML `|` preserves separate lines for the two tags. One build is published under both references. Commit-specific tags make it easier to identify and select previous builds; tags themselves can still be overwritten.

## 4. Troubleshooting

### 4.1 Invalid workflow YAML

The initial documented push failed before any Docker steps ran. GitHub reported:

```text
Invalid workflow file: .github/workflows/docker-hub-deploy.yml
(Line: 9, Col: 7): A sequence was not expected
```

![Workflow validation error](assets/cicd/03-yaml-error.png)

![Failed workflow run](assets/cicd/04-failed-run.png)

The error indicated an unexpected YAML sequence near the steps section. The workflow was saved again with the intended structure, committed and pushed:

```bash
git add .github/workflows/docker-hub-deploy.yml
git commit -m "fix: correct Docker workflow YAML structure"
git push
```

The next run succeeded. The exact original malformed line was not captured, so the precise indentation defect cannot be established retrospectively.

### 4.2 Docker access in WSL

During local verification, the Docker CLI was initially unavailable in WSL. After Docker Desktop integration was configured, the CLI became available but returned a permission error when accessing `/var/run/docker.sock`.

![Docker CLI initially unavailable](assets/cicd/07-docker-not-found.png)

A separate Windows administrator account also did not list the existing WSL distribution. Returning to the correct Windows account and reopening WSL allowed the environment to be checked without reinstalling Ubuntu.

```bash
groups
ls -l /var/run/docker.sock
```

The user belonged to the `docker` group and the socket was owned by `root:docker` with group read/write permissions. Docker subsequently worked without `sudo`. The exact change that resolved the initial permission error was not isolated.

## 5. Testing and Verification

### 5.1 GitHub Actions execution

| Run | Commit | Outcome | Duration |
|---|---|---|---|
| #2 | `93b0a09` | Failed workflow validation | Not recorded |
| #3 | `32bf02e` | Successful build and publication workflow | 29 seconds |

![Successful GitHub Actions workflow](assets/cicd/05-successful-run.png)

### 5.2 Docker Hub publication

Both `latest` and the commit-specific tag beginning `32bf02ebffbe0c1848` appeared in Docker Hub. The page temporarily displayed a zero-tag counter despite listing both tags. The tags were visible; their digests were not independently compared.

![Published image tags](assets/cicd/06-published-tags.png)

### 5.3 Pull the published image locally

```bash
docker pull akarim74/trackcount:latest
docker images
```

| Observed result | Value |
|---|---|
| Image ID | `d0351f5c3c38` |
| Disk usage | 215 MB |
| Content size | 52.8 MB |
| Pull result | Successful |

![Successful local image pull](assets/cicd/08-image-pull.png)

### 5.4 Integrate with Docker Compose

The Flask service was changed from a local build to an image reference:

**Before**

```yaml
flask:
  build:
    context: .
    dockerfile: flask-dockerfile
  depends_on:
    - redis
  environment:
    REDIS_HOST: redis
    REDIS_PORT: "6379"
```

**After**

```yaml
flask:
  image: akarim74/trackcount:latest
  depends_on:
    - redis
  environment:
    REDIS_HOST: redis
    REDIS_PORT: "6379"
```

![Updated Flask service](assets/cicd/09-compose-image.png)

NGINX and Redis were left unchanged. Redis still builds locally from its existing Dockerfile; it could instead reference `redis:8.10-alpine` directly because no customisation is present.

### 5.5 Local deployment

```bash
docker compose up -d --scale flask=3
```

The TrackCount stack appeared running in Docker Desktop, and the homepage was accessible at `http://localhost:8080`.

![Running Compose project](assets/cicd/10-running-stack.png)

![TrackCount homepage](assets/cicd/11-homepage.png)

The counter page also loaded successfully, displaying one recorded visit and identifying the Flask container that handled the request (`ea43e6b9d195`). This provides evidence of application functionality beyond the homepage.

![TrackCount counter page](assets/cicd/12-counter.png)

Repeated counter increments, distribution across all three replicas and persistence across restarts were not separately tested in this implementation.

## 6. Cleanup

The local stack was torn down using:

```bash
docker compose down
docker volume ls
```

The named volume `trackcount_redis-data` remained present. The existence of the volume confirms storage was retained, but does not independently prove Redis saved the counter to disk. Data from another Docker environment is not transferred by pulling an application image.

## 7. Limitations and Future Improvements

- The pipeline automatically publishes images, but the local application deployment is still started manually.
- The workflow builds the image but does not currently run automated application tests before publishing it.
- Future improvements could include adding automated tests and verifying the counter across multiple Flask replicas.

## 8. Key Learnings

- GitHub Actions can automate the build and publication of container images.
- Docker Hub tokens and GitHub Secrets avoid hardcoding credentials in workflow files.
- Build context and Dockerfile selection are separate settings.
- Commit-specific tags improve traceability, while `latest` provides a convenient reference.
- Docker Compose can consume a published image rather than build the application locally.
- A successful workflow should be followed by verification of its intended outcome.
- Application images and persistent application data are separate concerns.

## 9. Outcome

The automated build and publication workflow succeeded, both expected tags appeared in Docker Hub, the image was pulled locally, and TrackCount served its homepage and counter page using the updated Compose configuration. This demonstrates automated container image delivery with manual local deployment.
