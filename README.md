# Shift

个人主页，星轨背景 + 作品集轮播。

## 技术栈

- Vue 3 + Vite
- Canvas 星轨动画

## 开发

```bash
npm install
npm run dev
```

## 环境变量

复制 `.env.example` 为 `.env`，填写实际链接：

```bash
cp .env.example .env
```

| 变量 | 说明 |
|------|------|
| `VITE_QQ_URL` | QQ 链接 |
| `VITE_WECHAT_URL` | 微信链接 |
| `VITE_BILIBILI_URL` | B站链接 |
| `VITE_WECHAT_VIDEO_URL` | 视频号链接 |
| `VITE_DOUYIN_URL` | 抖音链接 |
| `VITE_GITHUB_URL` | GitHub 链接 |
| `VITE_GITEE_URL` | Gitee 链接 |
| `VITE_WORK_WP_URL` | WordPress 插件作品链接 |
| `VITE_WORK_VUE_URL` | Vue 作品链接 |
| `VITE_WORK_TS_URL` | TypeScript 作品链接 |

## 部署

构建产物在 `dist/` 目录，支持 EdgeOne Pages 等静态托管平台。

```bash
npm run build
```

部署时在平台环境变量中配置上述 `VITE_*` 变量即可。
