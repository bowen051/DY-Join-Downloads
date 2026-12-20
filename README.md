# 毒药爆款工作台 1.6.10 和同步助手 1.1.12

新用户下载对应的完整包，解压到可写目录，从文件夹内启动。使用管理员发放的激活码。下载无需登录 GitHub。

- [Windows x64 完整包](https://github.com/bowen051/DY-Join-Downloads/releases/latest/download/DY-Workbench-Windows.zip)
- [macOS 完整包，支持 Apple Silicon 和 Intel](https://github.com/bowen051/DY-Join-Downloads/releases/latest/download/DY-Workbench-macOS.zip)
- [Chrome / Edge 独立同步助手](https://github.com/bowen051/DY-Join-Downloads/releases/latest/download/DY-Sync-Extension.zip)
- [SHA-256 文件校验值](https://github.com/bowen051/DY-Join-Downloads/releases/latest/download/SHA256SUMS.txt)

## 多账号隔离

1. 在「账号数据」顶部点击「新增账号」，填写平台、备注、身份和分组。每个账号会使用独立的正式版 Google Chrome 资料目录。
2. 在官方后台登录，再回到同一窗口的「账号同步」标签页。无需退出原账号。每个新环境首次同步时，请在该窗口的 chrome://extensions/ 中开启开发者模式，用「加载已解压的扩展程序」选择工作台的 browser-extension 目录。
3. 刷新检测，核对昵称与账号 ID 后绑定。以后从原账号卡片打开即可。同步页链接只供相应环境使用。归档会暂停该环境的插件同步，保留浏览器资料。

## 已安装用户

保留原安装目录和 data。已获批的永久授权和原本机永久使用资格继续有效。免码接入和新申请已停用，请勿运行历史版本中的 DY-Join 工具。未接入在线更新的设备请先联系管理员领取激活码。

已接入 DY 的 1.6.8 用户请保存工作，退出原工作台服务，使用原启动脚本更新。关闭启动更新的用户可在退出后运行原目录里的「检查并自动更新」。无需重装。

已接入 DY 的 1.6.9 用户升级到 1.6.10 时，可在工作台设置中检查更新并点击「立即更新」。程序会校验更新包、备份数据库并重启，启动检查失败将恢复原程序。请等待操作完成并保持启动窗口开启。

## 浏览器同步助手

完整包内含 browser-extension，首次使用在 Chrome 或 Edge 扩展管理页开启开发者模式，加载已解压的插件文件夹。如使用独立版本，解压到固定目录后在工作台设置中确认绑定。已绑定的官方插件随工作台同步，任务结束并关闭插件弹窗后等待自动重载。旧页面可能需要刷新。
