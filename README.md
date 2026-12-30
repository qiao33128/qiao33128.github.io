# qiao33128.github.io

个人作品集静态站点，托管在 GitHub Pages。

## 本地预览

直接用浏览器打开 `index.html` 即可，无任何依赖或构建步骤。

## 发布

推送到 `main` 分支后，在仓库 `Settings → Pages → Build and deployment` 选择 `Deploy from a branch` / `main` / `/ (root)`，约 1–2 分钟后生效于 `https://qiao33128.github.io`。

## 自定义内容

`index.html` 中搜索 `TODO`，替换姓名、简介、项目、经历与邮箱（当前邮箱为占位值 `hello@example.com`）。项目描述已做脱敏，请勿直接写入公司内部数据。

## 绑定免费域名

1. 申请 `你的名字.eu.org`，在 eu.org 后台把 A 记录指向 `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`。
2. 在本仓库根目录新建无扩展名文件 `CNAME`，内容只写 `你的名字.eu.org`。
3. 在 `Settings → Pages → Custom domain` 填入该域名，等待自动签发 HTTPS 证书。
