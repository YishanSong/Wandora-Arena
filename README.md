# Wandora Arena

正式游戏：[打开 Wandora Arena](https://yishansong.github.io/Wandora-Arena/)

以 PCB 魔杖操作为主，网页显示真实对战与单人 AI 训练，保留工坊设备检测及真实比赛回放。正式版不包含独立预览、示例战斗或键盘模拟施法。

在自己的电脑启动配套的 `Start Arena Host.command`，连接已配置的魔杖，在网页点击 **CONNECT WAND**，在本机连接窗口确认并保持窗口打开。此仓库只发布网页，不包含本机 Host、PCB 固件、WAPP 或其他应用。

团队 AI：使用管理员单独发给你的成员邀请链接，或在工坊 **TEAM AI ACCESS** 输入成员访问码。每位成员的权限可单独撤销并会过期；Google 密钥只在独立后台的私密配置中，网页、GitHub 和 GitHub Actions 都不会收到它。队友也需要在各自电脑运行本机 Host 来连接 PCB。

目前每天全队最多 20 次 AI 请求、每成员最多 10 次，每分钟最多 4 次；训练策略与复盘各算一次。网络或额度不可用时，游戏显示并使用本机预设对手与规则复盘。

`.github/workflows/release-web.yml` 只组装并校验已审查的静态网页，不接触 AI 后台或其密钥。
