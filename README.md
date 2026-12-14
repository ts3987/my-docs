# my-docs

基于 MkDocs 与 Material 主题构建的开源软件开发课程静态文档，通过 GitHub Actions 自动部署到 GitHub Pages。

## 项目结构

- docs/：Markdown 文档（index.md、about.md、guide.md、api.md）
- mkdocs.yml：站点名称、主题与导航配置
- .github/workflows/deploy.yml：自动构建并部署的工作流

## 本地预览

```
python -m pip install mkdocs-material
mkdocs serve
```

## 网站地址

https://ts3987.github.io/my-docs/
