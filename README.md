# haiduka-ygopro-engine

用于存放《牌冢镇 · 败者为奴决斗物语》SillyTavern 角色卡的一键安装完整决斗引擎加密整合包。

整合包采用 AES-256-CBC 容器格式（`.hkpkg`）分发，包含：
- `client/`：YGOPro 游戏客户端与 WindBot
- `ygopro-server/`：已挂载事件钩子的本地决斗服务端
- `haiduka-bridge/`：桥接服务、MD 秘密卡包数据、角色配置与立绘伴侣页面
- `node/`：内置 Node.js 运行时
- `启动牌冢镇决斗伴侣.bat` 等启动脚本

请在角色卡首楼「入镇向导」中点击「一键安装并启动引擎」，酒馆插件或一键安装器会在本地自动完成下载、解码与解压。
