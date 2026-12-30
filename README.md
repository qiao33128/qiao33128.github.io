# qiao33128.github.io

王乔的个人作品集静态站点，内容取自 `resume-zh.json`，与简历共用深墨蓝 + 暗铜的克制编辑排版。

## 本地预览

直接用浏览器打开 `index.html` 即可，无依赖、无构建步骤。`photos/` 为精选摄影（去 EXIF、1200px / q78 压缩，共 16 张约 2.7 MB）；相机 RAW（`.rw2`）与镜子自拍不上传。

## 发布

推送到 `main` 分支后，GitHub Pages 自动部署至 `https://qiao33128.github.io`（仓库 Settings → Pages 已启用 `main` / `/ (root)`）。

## 内容与隐私

- 公开站点只放邮箱 `qiqi33128@163.com` 与 GitHub，刻意不放手机号；如需公开简历 PDF 或微信，请自行添加文件/链接。
- 如需修改内容，直接编辑 `index.html`；真实数据源在 `乔的笑/以前的笑/简历/resuml/resume-zh.json`。

## 绑定免费域名

1. 申请 `你的名字.eu.org`，在 eu.org 后台把 A 记录指向 `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`。
2. 在本仓库根目录新建无扩展名文件 `CNAME`，内容只写 `你的名字.eu.org`。
3. 在 `Settings → Pages → Custom domain` 填入该域名，等待自动签发 HTTPS 证书。
