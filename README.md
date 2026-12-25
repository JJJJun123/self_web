# self_web — 陈俊旭个人网页

线上地址：<https://me.jjjj789.win/>

纯静态单页，无构建步骤、无外部依赖、无跟踪脚本。改完文件直接部署即可。

## 结构

```
index.html            页面内容与站内导航
assets/css/style.css  响应式样式，配色和排版变量集中在 :root
assets/img/           曲线插图、头像与证书图片
```

## 本地预览

```bash
python3 -m http.server 8899 --bind 127.0.0.1
# 打开 http://localhost:8899
```

## 部署

服务器：Vultr VPS（45.76.111.206），nginx 站点目录 `/var/www/me`，
域名经 Cloudflare 代理（`me` 子域 A 记录 → 45.76.111.206，开启代理）。

```bash
rsync -avz --delete --exclude .git --exclude .github ./ root@45.76.111.206:/var/www/me/
```

HTTPS 证书由 certbot 管理，自动续期。

## 设计说明

2026-12-25 改版。首屏展示姓名、城市、CFA&FRM 和业务方向，履历按公司展开。维护时先读[项目设计说明](.github/DESIGN.md)，用 `frontend-design-verify` 检查电脑和手机布局。推送 master 会触发自动部署，本地预览无需推送。
