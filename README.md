# 方寸工作台 · GitHub Pages 镜像

这是 `https://yyz-d1gaugflfd0d39876-1525683225.tcloudbaseapp.com/` 的**整站静态镜像**，
用于备份与备用入口，不做任何改写。

- 镜像时间：2026-11-29
- 来源：腾讯云开发（CloudBase）静态托管 `yyz-d1gaugflfd0d39876`，逐文件比对字节数（149 个站点文件 / 197.8 MB，0 差异）
- 已排除：`__auth/`（CloudBase 登录中转页）、`cloud-admin/`、`data/probe2.json`（测试残留）
- 站点挂在仓库根路径，因为页面里的跨页导航都是 `/news.html`、`/apparatus/...` 这类绝对路径

## 这个镜像里什么能用、什么不能用

能用的：首页、木构图鉴、赛博水族箱、笔刷工作室、设计索引、微光（wg）、培养皿 2048、小程序官网、新闻页的历史内容（`news/archive/*.json` 是镜像时的快照）。

不能用的（依赖 CloudBase 云函数每天写静态托管，静态镜像拿不到新数据）：

- `news/data.json`、`news/archive/*.json`：停在镜像时刻，不会每天更新
- `apparatus/data.js`、`apparatus/data-masters.js`、`apparatus/aipapers/archive.html` 内嵌数据：同上
- `ai-art.html`：页面在，但它调用的 HTTP 网关接口不在

需要每天更新的版本，仍然看 CloudBase 原站。

## 怎么更新这个镜像

改完站点后，重新从云端整站拉一遍，覆盖本目录再提交即可。不要在这里手改页面——会被下一次镜像冲掉。
