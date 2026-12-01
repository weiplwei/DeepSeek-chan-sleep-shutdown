# Shut down after tasks finish

A Windows plugin for DeepSeek Harness. Shut down automatically when your tasks finish, with a 60-second countdown by default.

![Shutdown settings in light mode and the countdown in dark mode](https://raw.githubusercontent.com/weiplwei/DeepSeek-chan-sleep-shutdown/main/docs/preview.webp)

[中文](README.md)

## Use

- **Click** the floating whale button to switch shutdown on or off. When enabled, the whale falls asleep and the countdown starts once all main sessions are idle.
- **Right-click** to choose whether to shut down only after a successful run or after any completed run. The plugin remembers your choice.
- **Cancel shutdown** stops the countdown and switches shutdown off. Starting another task stops the current countdown and keeps shutdown enabled.
- Drag the button to move it. The button and its panels follow the DSH theme.

## Install

```sh
dsh plugin --profile web add github:weiplwei/DeepSeek-chan-sleep-shutdown
```

Restart DSH after installing. Shutdown starts in the off state.

MIT licensed. Server logic is based on [dsh-shutdown-after-task](https://github.com/virggle/dsh-shutdown-after-task), and event wiring draws on [dsh-win-toast-notify](https://github.com/yang040709/dsh-win-toast-notify).
