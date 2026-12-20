# FModel汉化
FModel 简体中文汉化包
=====================

安装方式
--------
1. 确认电脑已有兼容版本的 FModel。汉化包不含 FModel 原版程序或游戏资源。
2. 将压缩包内所有文件解压到 FModel.exe 所在目录。如果提示覆盖已有启动脚本，请选择覆盖。
3. 双击 FModel-zh-CN.cmd 启动。请勿单独运行 FModel-Snooper-zh-CN.exe。

版本适配
--------
3D 查看器适配的 FModel.exe SHA256：
E88C5A785D830BA081EBFA7FE9DD053A6327DE5AAC877E60BAA16BAE9D295E84

启动脚本会校验同目录的 FModel.exe。指纹匹配时启用中文 UI 和中文 3D 查看器。版本不匹配时，启动脚本会自动运行原版 FModel.exe，跳过 3D 查看器适配。

汉化组件不更改游戏目录、导出设置及已有查看器布局。中文查看器布局单独保存在 Output\.data\snooper.zh-CN.ini，英文布局会保留。

常见问题
--------
• 未显示中文时，请从解压目录运行 FModel-zh-CN.cmd。
• 更新 FModel 后如果查看器恢复英文，这是版本保护措施，防止旧版适配组件干扰新版程序。
• 不修改游戏 Pak 文件，不影响游戏文件。
