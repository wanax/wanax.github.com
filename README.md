# 陋室 (sonnewilling.com)

基于 [Hugo](https://gohugo.io/) 与 [Congo v2](https://jpanther.github.io/congo/) 主题搭建的个人博客，通过 GitHub Actions 自动构建并部署至 GitHub Pages。

## 本地预览

```powershell
hugo server -D
```

启动后访问 http://localhost:1313/ 即可实时预览（包含草稿）。

## 发布流程

1. 在 `content/posts/` 新增或修改文章，图片放在 `static/` 对应目录下；
2. 本地 `hugo server -D` 确认无误；
3. 提交并推送到 `main` 分支：
   ```powershell
   git add .
   git commit -m "post: xxx"
   git push origin main
   ```
4. GitHub Actions 将在约 1 分钟内自动完成构建并上线至 https://sonnewilling.com/。
