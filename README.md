# 蛋的工坊游戏官网

蛋的工坊响应式静态官网，集中展示六款不同题材的独立游戏作品。

## 游戏作品

- 三国鹿鼎记
- 骑士风云
- 末世大领主
- 勇者你过来啊！
- 这是好事儿啊！
- 天数神器

网站中的试玩按钮会跳转至每款游戏对应的 TapTap 页面。

## 本地预览

项目没有第三方依赖，直接打开 `index.html` 即可。推荐在目录中启动附带的本地预览服务器：

```powershell
node server.mjs
```

然后访问 <http://localhost:4173>。

## 上传到 GitHub

将本目录中的全部文件上传到 GitHub 仓库即可。使用 Git 命令时：

```bash
git add .
git commit -m "Add Egg Workshop game website"
git branch -M main
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main
```

如果仓库已经设置过远程地址，请跳过 `git remote add origin`。

## 发布到 GitHub Pages

项目已经包含 `.github/workflows/pages.yml`，推送到 `main` 或 `master` 分支后会自动部署。

首次使用时，在 GitHub 仓库中进入：

1. `Settings`
2. `Pages`
3. 将 `Source` 设置为 `GitHub Actions`
4. 等待仓库顶部 `Actions` 页面中的部署任务完成

网站地址通常是：

```text
https://你的用户名.github.io/你的仓库名/
```

## 其他部署方式

可直接部署到 GitHub Pages、Cloudflare Pages、Netlify、Vercel 或任意静态网站空间。部署目录就是项目根目录。

## 文件

- `index.html`：页面内容与 SEO 信息
- `styles.css`：视觉、布局和响应式样式
- `script.js`：移动导航、滚动动效与轻量视差
- `assets/`：TapTap 公开游戏封面、图标与实机截图
- `.github/workflows/pages.yml`：GitHub Pages 自动部署流程
- `server.mjs`：零依赖本地预览服务器

## 素材说明

游戏名称、介绍、封面、图标及实机画面来自对应的 TapTap 公开游戏页面，相关内容版权归原作者所有。

## 开源许可

当前仓库未附带开源许可证。除非另行授权，源代码与网站内容默认保留所有权利。
