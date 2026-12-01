# GeoPyrX project page

静态项目网页，全部文件在 `docs/` 里，使用相对路径，不依赖任何外部字体、脚本或 CDN。

## 发布到 GitHub Pages

1. 把 `docs/` 文件夹放进项目仓库根目录并推送到 `main`。
2. 仓库 Settings > Pages：Source 选 Deploy from a branch，分支 `main`，文件夹 `/docs`，点 Save。
3. 等几分钟后打开 `https://<用户名>.github.io/<仓库名>/`。

## 本地预览

直接双击 `docs/index.html`，或在该文件夹运行 `python3 -m http.server` 后访问 `http://localhost:8000`。

## 可以改的地方

- 作者与单位：`docs/index.html` 中搜索 `AUTHORS`，取消注释并填写。
- 论文 / 代码 / 数据链接：搜索 `LINKS`。
- 图片：`docs/assets/fig1.webp` 至 `fig6.webp`，对应稿件图 1 至图 6。
