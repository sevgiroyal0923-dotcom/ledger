我的账本 · 离线可部署版
================================

文件说明
- index.html            账本主程序
- manifest.webmanifest  App 名称 / 图标 / 全屏设置
- sw.js                 离线缓存（Service Worker）
- icon-192.png          桌面图标
- icon-512.png          高清图标
- apple-touch-icon.png  iPhone 桌面图标

部署到 Cloudflare Pages（免费，约 5 分钟）
1. 打开 https://dash.cloudflare.com/sign-up ，用邮箱注册并登录
2. 左侧菜单 Workers & Pages → Create application → Pages → Upload assets
3. 项目名填 mona-ledger → Create project
4. 把本文件夹里的全部文件拖进上传框（也可以直接上传这个 zip）
5. 点 Deploy site，得到类似 https://mona-ledger.pages.dev 的网址
6. iPhone 用 Safari 打开该网址 → 底部「分享」→「添加到主屏幕」

部署好之后
- Wi-Fi、4G、5G 都能打开，不再依赖电脑
- 第一次打开会缓存到手机；之后没网、飞行模式也能打开和记账
- 数据只存在手机本地，不会上传到服务器

更新版本
- 替换 index.html，同时把 sw.js 第一行 mona-ledger-v1 改成 v2 / v3，再重新上传
- 手机上把旧图标删掉重新添加，确保拿到新缓存

注意
- 别用无痕模式；别清理 Safari 网站数据，否则账本会丢
- 换手机 / 清缓存前，先到「我的 → 导出备份」存一份 JSON
- iPhone 上导出备份如遇下载没反应，可先用另一台设备打开同一网址导出
