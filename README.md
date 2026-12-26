# 分号（Fenhao）— 免费 Mac 微信双开与多开管理器

原生 macOS 微信 4.x 独立沙盒分身工具，**完全免费、不限分身数量与修复次数**。

![分号 macOS 实机主窗口截图](screenshots/fenhao-main.png)

官网与下载：**[https://fenhao.app/](https://fenhao.app/)**  
更新日志：[https://fenhao.app/changelog/](https://fenhao.app/changelog/) · 使用指南：[https://fenhao.app/guides/](https://fenhao.app/guides/)

> 说明：本仓库用于发布说明、常见问题与用户反馈（Issues）。分号为独立第三方 macOS 辅助工具，与腾讯公司及微信无隶属、合作或官方授权关系。

## 为什么做「分号」？

官方 Mac 版微信只能登录一个账号；网上常见的终端命令 `open -n` 无法隔离容器和区分图标，而不少同类图形工具会限制免费创建/修复次数。

分号把这件高频小事做成了一款**克制、纯离线、完全免费**的原生 macOS 工具：

- **完全免费，不限数量与修复次数**：不弹窗付费，不限制分身数量与升级重建次数。
- **独立沙盒隔离，无注入零魔改**：基于本机官方 Mac 微信 4.x 复制生成，分配独立 Bundle ID 与 App Group，保留 App Sandbox 与内嵌库原始签名，不注入防撤回/群控等动态库。
- **退出管理器后独立运行**：按 `⌘Q` 退出分号后，各个微信仍可照常启动与运行，不装后台登录项。
- **自定义外观与彩色菜单栏**：15 种预设色、系统取色器、54 款内置图标及本地图片导入；5 个以上账号自动切换紧凑列表（支持 `⌘F` 搜索与状态筛选）并合并菜单栏图标。
- **Dock 未读角标汇总**：可为每个微信单独设置系统通知与角标，并在分号图标统一汇总。
- **聊天记录迁移外接固态盘**：按分身将应用包与 `xwechat_files` 放进 APFS 外接盘，切换前后递归比对文件内容，并校验卷 UUID 实现缺盘暂停防覆盖。
- **跟随原版静默同步与一键修复**：先更原版微信、退出分身即可原子替换同步并保留聊天记录；内置签名与沙盒体检。
- **应用内自动更新与 Apple 公证**：Developer ID 签名并完成 Apple 公证，提供 SHA-256 校验值。

## 系统要求与下载

- **系统要求**：macOS 14.0 及以上（Apple 芯片与 Intel 通用版）
- **客户端要求**：本机已安装官方 Mac 微信 4.x（`/Applications/WeChat.app`）
- **官方下载地址**：前往 **[fenhao.app](https://fenhao.app/)** 下载最新版通用安装包（页面提供 SHA-256 校验值）

## 常用指南

- [Mac 微信怎么双开与多开？免费不限数量教程](https://fenhao.app/guides/mac-wechat-clone/)
- [Mac 微信 4.x 命令行双开教程 vs 分号](https://fenhao.app/guides/mac-wechat-command-line-vs-fenhao/)
- [Mac 微信分身会封号吗？独立沙盒与注入插件的区别详解](https://fenhao.app/guides/mac-wechat-clone-safe/)
- [macOS 应用分身原理详解：独立沙盒、Bundle ID 与容器隔离](https://fenhao.app/guides/macos-app-clone-sandbox/)
- [Mac 微信聊天记录迁移外接硬盘教程](https://fenhao.app/guides/wechat-external-drive/)
- [Mac 微信更新后分身打不开？同步更新与故障修复手册](https://fenhao.app/guides/wechat-update-fix/)

## 问题反馈

遇到使用问题、兼容性报错或有功能建议，欢迎在本仓库提交 **Issue**，并附上你的 macOS 版本、Mac 微信版本与分号版本号。
