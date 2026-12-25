<p align="center"><img src="icon.png" width="112" alt=""></p>
<h1 align="center">Robot Playground</h1>
<p align="center">ZCode 插件：说一句话，看模型操控双臂机器人。</p>

## 安装

1. 打开 ZCode，进入「插件市场」→「添加」→「添加插件市场」。
2. 粘贴下面的链接，勾选确认，再点「添加插件市场」。

   ```
   https://panda920.github.io/robot-playground/marketplace.json
   ```

3. 切到「个人」，在 Robot Playground 右边点「安装」。

然后新建任务，选一个能看图的模型（GLM-5.4 或 GLM-5.3-Flash），发送 `/robot`。

不需要另外安装 Node。目前在 Mac 版 ZCode 4.2.1 上测试过，Windows 还没有测过。

## 说明

全部内容在本机的 3D 仿真里运行。场景与任务来自 RoboDojo，机械臂模型为 ARX X5，各开源组件的许可见插件包内的 `THIRD-PARTY-NOTICES.txt`。场景中的部分第三方物体模型可能另有权利人；如有问题请提 issue，会及时处理。
