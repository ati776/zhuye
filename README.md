# Gvboard User

Gvboard 用户端静态资源（前后端分离部署）。

## 文件

- `index.html`、`assets/`：Vue 3 用户端构建产物
- `config.js`：运行时配置（API 地址与主题）
- `.nojekyll`：便于直接部署到 GitHub Pages 等静态托管

## 配置

`config.js` 当前指向：

```js
window.APP_CONFIG = {
  api: 'https://xin.137531.xyz/api/zfifo6moyc',
  // theme ...
}
```

部署时需将 `/api/` 与 `/sss` 反向代理到 Gvboard 后端，并保持 `config.js` 中的 API 地址可访问。

本仓库为编译后的静态文件，包含站点自定义改动（VAPTCHA、注册完整邮箱、客户端下载统计、iPhone 教程卡片等），基于 Gvboard v0.1.24。
