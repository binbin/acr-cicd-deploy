# Nginx 反向代理配置模板

## 前提条件

- 泛域名 SSL 证书已部署到服务器（如 `/etc/nginx/conf.d/51chifeng.crt`）
- 已安装 Nginx
- 域名 DNS 已解析到服务器 IP

## 单服务模板

HTTPS 配置（`/etc/nginx/conf.d/<domain>.conf`）：

```nginx
server {
    listen 443 ssl;
    server_name <subdomain.domain.com>;

    ssl_certificate /etc/nginx/conf.d/<domain>.crt;
    ssl_certificate_key /etc/nginx/conf.d/<domain>.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:<port>;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    access_log /var/log/nginx/<subdomain.domain.com>.access.log;
    error_log /var/log/nginx/<subdomain.domain.com>.error.log;
}
```

HTTP → HTTPS 重定向（`/etc/nginx/conf.d/<domain>_http.conf`）：

```nginx
server {
    listen 80;
    server_name <subdomain.domain.com>;
    return 301 https://$server_name$request_uri;
}
```

## 多路径代理模板（前端 + API 同域名）

适用于前端和 API 共享同一域名，通过路径前缀区分的场景：

```nginx
server {
    listen 443 ssl;
    server_name <domain>;

    ssl_certificate /etc/nginx/conf.d/<cert>.crt;
    ssl_certificate_key /etc/nginx/conf.d/<cert>.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    # API 代理（带流式响应支持）
    location /api/ {
        proxy_pass http://127.0.0.1:<api-port>/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;

        # 长超时（支持 SSE / 流式响应）
        proxy_connect_timeout 30s;
        proxy_send_timeout 300s;
        proxy_read_timeout 300s;
        send_timeout 300s;
        proxy_buffering off;
        proxy_request_buffering off;
        gzip off;
    }

    # Admin API
    location /admin-api/ {
        proxy_pass http://127.0.0.1:<admin-api-port>/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    # Admin 前端
    location /admin/ {
        proxy_pass http://127.0.0.1:<admin-port>/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    # 主前端（兜底）
    location / {
        proxy_pass http://127.0.0.1:<frontend-port>;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    access_log /var/log/nginx/<domain>.access.log;
    error_log /var/log/nginx/<domain>.error.log;
}
```

## 配置验证与应用

```bash
# 写入配置文件
ssh <user>@<host> "sudo tee /etc/nginx/conf.d/<filename>.conf" << 'NGINX_EOF'
<配置内容>
NGINX_EOF

# 验证语法
ssh <user>@<host> "sudo nginx -t"

# 重载（不中断现有连接）
ssh <user>@<host> "sudo systemctl reload nginx"
```

## 注意事项

- `proxy_pass` 末尾的 `/` 很重要：`location /api/` + `proxy_pass http://x:port/` 会把 `/api/foo` 映射为 `/foo`
- 流式响应（SSE）必须关闭 `proxy_buffering` 和 `gzip`
- 每个 `location` 块都需要完整的 proxy headers
- 配置文件命名建议：用下划线替换域名中的点和连字符（如 `gs_51chifeng_cn.conf`）
