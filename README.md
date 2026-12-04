# 太阳系 · 3D 互动教学

静态站点，部署于 GitHub Pages，自定义域名：`sky.mydsart.work`

## 页面

- `index.html` — 太阳系运行 3D 模型（首页）
- `home.html` — 介绍/导航页
- `sun.html`、`moon.html`、八大行星页面 — 单体 3D 教学模型
- `voice/` — 配音与字幕资源
- `vendor/three.module.js` — Three.js 本地依赖

## 本地预览

在目录下启动任意静态服务器，例如：

```bash
python3 -m http.server 8000
```

然后打开 `http://localhost:8000`。
