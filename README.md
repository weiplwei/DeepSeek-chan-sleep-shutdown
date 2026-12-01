# 任务完成后关机

DeepSeek Harness 的 Windows 插件。长任务跑完后自动关机，默认留出 60 秒取消时间。

![浅色主题下的关机条件面板与深色主题下的关机倒计时](https://raw.githubusercontent.com/weiplwei/DeepSeek-chan-sleep-shutdown/main/docs/preview.webp)

[English](README.en.md)

## 使用

- **点右下角按钮**开启或关闭。开启后大肥鱼会换成睡觉图标，等所有主会话空闲后开始倒计时。
- **右键按钮**选择仅成功时关机，或无论成败都关机。设置会保留。
- 倒计时期间可点**取消关机**并退出关机模式。开始新任务也会取消当次倒计时，关机模式继续开启。
- 按钮可拖动，位置会记住。按钮和面板跟随 DSH 的深浅主题。

## 安装

```sh
dsh plugin --profile web add github:weiplwei/DeepSeek-chan-sleep-shutdown
```

安装后重启 DSH。插件启动时默认关闭关机模式。

MIT 许可。服务端逻辑基于 [dsh-shutdown-after-task](https://github.com/virggle/dsh-shutdown-after-task)，事件挂接参考 [dsh-win-toast-notify](https://github.com/yang040709/dsh-win-toast-notify)。
