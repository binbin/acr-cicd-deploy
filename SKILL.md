---
name: acr-cicd-deploy
description: "为项目配置 Git Tag 触发的 CI/CD 流水线：GitHub Actions 构建 Docker 镜像、推送到阿里云 ACR、SSH 自动部署到远程服务器（拉取新镜像、重启服务、清理旧镜像）。可选配置 Nginx 反向代理 + SSL。当用户提到"部署"、"CI/CD"、"自动发布"、"tag 部署"、"Docker 上线"、"配置 ACR"、"一键部署"时使用此技能。"
---

# ACR CI/CD Deploy

为任意项目配置完整的 Tag 触发式 CI/CD 流水线。打 tag 后自动构建 Docker 镜像、推送阿里云 ACR、部署到远程服务器。

## 适用场景

- 项目已有 Dockerfile，需要自动化构建和部署
- 使用阿里云容器镜像服务（ACR）作为私有镜像仓库
- 目标服务器通过 SSH 访问，使用 Docker Compose 管理服务
- 可选：需要 Nginx 反向代理 + SSL（泛域名证书）

## 工作流程

### 1. 信息收集

开始前收集以下信息：

| 信息项 | 如何获取 | 示例 |
|--------|----------|------|
| Git remote URL | `git remote -v` | `git@github.com:user/repo.git` |
| 现有 Dockerfile | `ls Dockerfile*` | `Dockerfile` |
| docker-compose.yml | `ls docker-compose*.yml` | 是否存在 |
| ACR 镜像地址 | 检查现有脚本或 compose 文件中的 `image:` | `registry.cn-beijing.aliyuncs.com/ns/repo` |
| 服务器部署目录 | 询问用户 | `/www/myapp` |
| 服务器 SSH 用户 | 询问用户或检查 `~/.ssh/config` | `ubuntu` |
| 服务器 IP | 询问用户或从 SSH config 获取 | `82.157.x.x` |
| 服务监听端口 | 检查 Dockerfile 的 EXPOSE 或 compose | `3000`, `8787` |
| 是否需要 Nginx | 询问用户 | 新域名需要 |
| 构建参数 | 检查 Dockerfile 中的 ARG | `VITE_API_URL` |

### 2. 创建 GitHub Actions Workflow

在项目根目录创建 `.github/workflows/deploy.yml`。

根据项目类型选择合适的模板，参考 `references/workflow-templates.md`：

- **单服务项目**（只有一个 Dockerfile）：使用单服务模板
- **多服务项目**（monorepo / 多个 Dockerfile）：使用 matrix 策略模板
- **无 compose 在 repo 中**（compose 仅在服务器上）：deploy job 省略 SCP 步骤

关键设计决策：

- 触发方式固定为 `push tags: v*`
- 镜像双标签：`版本号` + `latest`
- 使用 GHA cache 加速构建
- deploy job 通过 `needs` 依赖 build job
- SCP 同步 compose 文件时加 `overwrite: true`
- SSH 部署脚本以 `set -e` 开头确保失败即停
- 部署流程：先 `docker compose down` → 删除旧镜像 → `pull` → `up -d`
- 最后执行 `docker image prune -af --filter "until=24h"` 清理旧镜像

### 3. 配置 GitHub Secrets

通过 `gh` CLI 批量设置，避免手动到网页操作：

```bash
cd /path/to/project

# 部署凭据
gh secret set DEPLOY_HOST --body "<server-ip>"
gh secret set DEPLOY_USER --body "<ssh-user>"
gh secret set DEPLOY_SSH_KEY < ~/.ssh/id_rsa

# ACR 凭据
gh secret set ALIYUN_ACR_USERNAME --body "<acr-username>"
gh secret set ALIYUN_ACR_PASSWORD --body "<acr-password>"

# 如果有构建参数（如 NEXT_PUBLIC_* 等需要在构建时注入的变量）
gh secret set NEXT_PUBLIC_XXX --body "<value>"
```

ACR 凭据获取方式（按优先级）：
1. 从服务器 Docker config 解码：`cat ~/.docker/config.json`，base64 解码 `auth` 字段
2. 从已配好的同账号其他项目复制
3. 询问用户

### 4. 服务器准备

确保部署目录存在且 SSH 用户有写权限：

```bash
ssh <user>@<host> "sudo mkdir -p <deploy-dir> && sudo chown -R <user>:<user> <deploy-dir>"
```

确保 SSH 用户在 docker 组中（免 sudo 执行 docker）：

```bash
ssh <user>@<host> "sudo usermod -aG docker <user>"
```

验证：`ssh <user>@<host> "id <user> | grep -o docker"`

### 5. 更新 docker-compose.yml（如适用）

如果项目的 `docker-compose.yml` 使用 `build:` 指令，需改为 `image:` 指令拉取 ACR 镜像：

```yaml
# 改前
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile

# 改后
services:
  app:
    image: registry.cn-beijing.aliyuncs.com/<namespace>/<image>:latest
```

端口冲突处理：检查服务器现有端口占用 `sudo ss -tlnp | grep :<port>`，如冲突则改用其他端口并通过环境变量参数化：`"${HOST_PORT:-3003}:3000"`。

### 6. 配置 Nginx（可选）

仅在需要域名访问时配置。参考 `references/nginx-templates.md`。

配置完成后验证并重载：

```bash
sudo nginx -t && sudo systemctl reload nginx
```

提醒用户添加 DNS 记录指向服务器 IP。

### 7. 首次部署

提交 workflow 并打 tag 触发：

```bash
git add .github/workflows/deploy.yml
git commit -m "feat(ci): add tag-triggered build, push & deploy workflow"
git push origin main
git tag v0.1.0
git push origin v0.1.0
```

### 8. 监控构建

使用 `gh` CLI 跟踪 CI 状态：

```bash
gh run list --limit 3
gh run view <run-id> --json jobs --jq '.jobs[] | "\(.name) -> \(.status) \(.conclusion)"'
```

构建失败时获取日志：

```bash
gh api repos/<owner>/<repo>/actions/runs/<run-id>/jobs \
  --jq '.jobs[] | select(.name=="deploy") | .id' \
  | xargs -I {} gh api repos/<owner>/<repo>/actions/jobs/{}/logs 2>&1 | tail -30
```

### 9. 验证部署

```bash
ssh <user>@<host> "docker compose -f <deploy-dir>/docker-compose.yml ps"
```

## 常见问题排查

| 错误 | 原因 | 解决方案 |
|------|------|----------|
| ACR login 403 Forbidden | ACR 用户名/密码错误 | 确认使用 ACR 固定密码而非阿里云账号密码 |
| SCP `Permission denied` | 部署目录权限不对 | `sudo chown -R <user> <deploy-dir>` |
| SCP `Cannot open: File exists` | tar 解压冲突 | 加 `overwrite: true` |
| SCP `tar: empty archive` | sparse-checkout 的文件不在 repo 中 | 移除 SCP 步骤，compose 已在服务器上 |
| `docker compose pull` 失败 | 镜像名/命名空间错误 | `docker manifest inspect <image>` 验证 |
| 部署后还是旧版本 | 镜像未强制重新拉取 | 使用 `pull_policy: always` + 先 `down` 容器再删除镜像 |
| 端口冲突 | 服务器已有服务占用 | `sudo ss -tlnp` 查看并改用其他端口 |
| Vite 环境变量不生效 | `import.meta.env.*` 是构建时注入 | 在 Dockerfile ARG + workflow build-args 传入 |
| SSH `Permission denied (publickey)` | SSH key 不匹配 | 确认 `DEPLOY_SSH_KEY` 是正确的私钥 |

## 资源

参考 `references/` 目录获取 workflow 和 nginx 配置模板。
