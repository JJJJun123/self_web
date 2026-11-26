# self_web — 陈俊旭个人网页

线上地址：<https://me.jjjj789.win/>

纯静态单页，无构建步骤、无外部依赖、无跟踪脚本。改完文件直接部署即可。

## 结构

```
index.html            页面内容与站内导航
assets/css/style.css  响应式样式，配色和排版变量集中在 :root
assets/img/           头像与证书图片
```

## 本地预览

```bash
python3 -m http.server 8899
# 打开 http://localhost:8899
```

## 部署

服务器：Vultr VPS（45.76.111.206），nginx 站点目录 `/var/www/me`，
域名经 Cloudflare 代理（`me` 子域 A 记录 → 45.76.111.206，开启代理）。

```bash
rsync -avz --delete --exclude .git ./ root@45.76.111.206:/var/www/me/
```

HTTPS 证书由 certbot 管理，自动续期。

## 设计说明

冷白底、深色文字和蓝色强调，使用系统字体。桌面双栏首屏，窄屏单栏。中证债券平台放在金仕达经历中单独呈现。页面通过 HTML 和 CSS 渲染，站内跳转使用原生链接。
