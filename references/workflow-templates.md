# GitHub Actions Workflow Templates

## 单服务项目模板

适用于只有一个 Dockerfile 的项目。

```yaml
name: Build, Push & Deploy

on:
  push:
    tags:
      - "v*"

env:
  REGISTRY: registry.cn-beijing.aliyuncs.com
  IMAGE: registry.cn-beijing.aliyuncs.com/<namespace>/<image-name>
  DEPLOY_DIR: <server-deploy-directory>

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-buildx-action@v3

      - name: Log in to Aliyun ACR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ secrets.ALIYUN_ACR_USERNAME }}
          password: ${{ secrets.ALIYUN_ACR_PASSWORD }}

      - name: Extract version from tag
        id: meta
        run: |
          VERSION=${GITHUB_REF_NAME#v}
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
          TAGS="${{ env.IMAGE }}:$VERSION"
          TAGS="$TAGS,${{ env.IMAGE }}:latest"
          echo "tags=$TAGS" >> "$GITHUB_OUTPUT"

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          file: Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          # build-args: |          # 如有构建参数，取消注释
          #   ARG_NAME=${{ secrets.SECRET_NAME }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
        with:
          sparse-checkout: |
            docker-compose.yml

      - name: Sync compose file to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          source: "docker-compose.yml"
          target: ${{ env.DEPLOY_DIR }}
          overwrite: true

      - name: Pull image, restart & cleanup
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          script: |
            set -e
            cd ${{ env.DEPLOY_DIR }}
            docker login -u ${{ secrets.ALIYUN_ACR_USERNAME }} -p ${{ secrets.ALIYUN_ACR_PASSWORD }} ${{ env.REGISTRY }}
            docker compose pull
            docker compose up -d
            docker image prune -f
```

## 单服务项目模板（无 SCP）

适用于 docker-compose.yml 不在 Git 仓库中、仅存在于服务器上的情况。

```yaml
name: Build, Push & Deploy

on:
  push:
    tags:
      - "v*"

env:
  REGISTRY: registry.cn-beijing.aliyuncs.com
  IMAGE: registry.cn-beijing.aliyuncs.com/<namespace>/<image-name>
  DEPLOY_DIR: <server-deploy-directory>

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-buildx-action@v3

      - name: Log in to Aliyun ACR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ secrets.ALIYUN_ACR_USERNAME }}
          password: ${{ secrets.ALIYUN_ACR_PASSWORD }}

      - name: Extract version from tag
        id: meta
        run: |
          VERSION=${GITHUB_REF_NAME#v}
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
          TAGS="${{ env.IMAGE }}:$VERSION"
          TAGS="$TAGS,${{ env.IMAGE }}:latest"
          echo "tags=$TAGS" >> "$GITHUB_OUTPUT"

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          file: Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest

    steps:
      - name: Pull image, restart & cleanup
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          script: |
            set -e
            cd ${{ env.DEPLOY_DIR }}
            docker login -u ${{ secrets.ALIYUN_ACR_USERNAME }} -p ${{ secrets.ALIYUN_ACR_PASSWORD }} ${{ env.REGISTRY }}
            docker compose pull
            docker compose up -d
            docker image prune -f
```

## 多服务项目模板（Matrix 策略）

适用于 monorepo 或多个 Dockerfile 的项目。

```yaml
name: Build, Push & Deploy

on:
  push:
    tags:
      - "v*"

env:
  REGISTRY: registry.cn-beijing.aliyuncs.com
  IMAGE_PREFIX: registry.cn-beijing.aliyuncs.com/${{ secrets.ALIYUN_ACR_NAMESPACE }}/<project-name>
  DEPLOY_DIR: <server-deploy-directory>

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        include:
          - service: backend
            dockerfile: services/Dockerfile
            build-args: ""
          - service: frontend
            dockerfile: apps/web/Dockerfile
            build-args: |
              VITE_API_URL=/api
          # 按需增加更多服务

    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-buildx-action@v3

      - name: Log in to Aliyun ACR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ secrets.ALIYUN_ACR_USERNAME }}
          password: ${{ secrets.ALIYUN_ACR_PASSWORD }}

      - name: Extract version from tag
        id: meta
        run: |
          VERSION=${GITHUB_REF_NAME#v}
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
          echo "tags<<EOF" >> "$GITHUB_OUTPUT"
          echo "${{ env.IMAGE_PREFIX }}-${{ matrix.service }}:$VERSION" >> "$GITHUB_OUTPUT"
          echo "${{ env.IMAGE_PREFIX }}-${{ matrix.service }}:latest" >> "$GITHUB_OUTPUT"
          echo "EOF" >> "$GITHUB_OUTPUT"

      - name: Build and push ${{ matrix.service }}
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ${{ matrix.dockerfile }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          build-args: ${{ matrix.build-args }}
          cache-from: type=gha,scope=${{ matrix.service }}
          cache-to: type=gha,mode=max,scope=${{ matrix.service }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
        with:
          sparse-checkout: |
            docker

      - name: Sync compose files to server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          source: "docker/docker-compose.yml,docker/init.sql"
          target: ${{ env.DEPLOY_DIR }}
          strip_components: 1
          overwrite: true

      - name: Pull images, restart & cleanup
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          script: |
            set -e
            cd ${{ env.DEPLOY_DIR }}
            docker login -u ${{ secrets.ALIYUN_ACR_USERNAME }} -p ${{ secrets.ALIYUN_ACR_PASSWORD }} ${{ env.REGISTRY }}
            docker compose pull
            docker compose up -d
            docker image prune -f
```

## GitHub Secrets 速查

| Secret | 用途 | 获取方式 |
|--------|------|----------|
| `DEPLOY_HOST` | 服务器 IP | `curl ipinfo.io/ip` |
| `DEPLOY_USER` | SSH 用户名 | 通常 `ubuntu` |
| `DEPLOY_SSH_KEY` | SSH 私钥 | `cat ~/.ssh/id_rsa` |
| `ALIYUN_ACR_USERNAME` | ACR 登录用户名 | 阿里云控制台 > 容器镜像服务 > 访问凭证 |
| `ALIYUN_ACR_PASSWORD` | ACR 登录密码 | 同上，设置固定密码 |
| `ALIYUN_ACR_NAMESPACE` | ACR 命名空间（仅多服务） | 阿里云控制台 > 命名空间列表 |

批量设置命令：

```bash
gh secret set DEPLOY_HOST --body "<ip>"
gh secret set DEPLOY_USER --body "<user>"
gh secret set DEPLOY_SSH_KEY < ~/.ssh/id_rsa
gh secret set ALIYUN_ACR_USERNAME --body "<username>"
gh secret set ALIYUN_ACR_PASSWORD --body "<password>"
```
