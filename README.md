# 林火之外 · v0.9.6

[横屏试玩](https://michelledxt567-cpu.github.io/beyond-the-campfire/) · [双人联机专页](https://campfire-duo-567.evenblossom3.chatgpt.site/play) · [源码与局域网版](game-source.zip)

本次更新重绘了八道营火料理、连续岩层和洞口外的月夜松林，并上移教学字幕。

选中木屋右侧的家具名，点「旋转 90°」调整方向。营火菜谱每行四道，红心表示恢复量。岩洞的矿石与琥珀位于火圈外的短岔路，先点火再取宝。看到黄井或蓝井可按 E 或点手掌传送，两井共用一次机会。

手机横屏游玩。电脑可用 WASD 移动，E 交互。存档保存在当前浏览器，换网址前可在双人模式复制存档码。

同一 Wi-Fi 联机请解压源码包，在 Windows 电脑双击 LAN.cmd，保持窗口运行。需要 Node.js 24.4 或更高版本。两人都用浏览器打开窗口显示的同一个局域网地址，在双人模式创建或加入房间。只在可信私人网络使用，按 Ctrl+C 停止。局域网和公网的房间及榜单各自独立。

## 微信小游戏

解压 game-source.zip 后，在源码根目录使用 Node.js 24 执行 `node wechat/build.mjs`，将生成的 dist/wechat 导入微信开发者工具。执行 `node wechat/cloud-build.mjs` 单独生成 dist/cloudfunctions/campfire，在绑定的微信云环境部署云函数。好友榜使用 friends 开放数据域。

无尽模式沿主路进入下一片森林，得分只计无尽榜。主菜单左下角可设置昵称、查看个人战绩。双人模式使用微信云开发，双人榜在房间面板右下角。遇到狐狸可用火把追回物资。

微信版保留两份轮换存档。更新请保持 AppID 不变，勿清除本机数据。详见源码包中的 wechat/README.md。
