# 在 ghostty 中配置 Claude Code 完成通知

中文 | [English](README.md)

## 概述

这个配置展示了如何在 Claude Code 任务完成后，通过 ghostty 终端发送桌面通知。Claude Code 支持 hooks 机制，可以在特定事件发生时执行自定义命令。

![示例截图：ghostty中的Claude Code通知](example.png)

## 配置步骤

### 1. 编辑配置文件
打开或创建 Claude Code 的配置文件：
```bash
vim ~/.claude/settings.json
```

### 2. 添加 stop hook 配置
在配置文件的 `hooks` 部分添加以下内容。这是**推荐**命令——它会动态解析终端设备，即使 hook 进程自身没有控制终端也能正常工作：
```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "printf '\\e]9;Claude Code 任务执行完成\\e\\\\' > /dev/$(ps -o tty= -p $PPID | tr -d ' ')"
          }
        ]
      }
    ]
  }
}
```

> **更简单的写法：** 如果你的 hook 总是带有控制终端，可以直接重定向到 `/dev/tty`：
> ```json
> "command": "printf '\\e]9;Claude Code 任务执行完成\\e\\\\' > /dev/tty"
> ```
> 这种写法更短，但当进程没有控制终端时，写入 `/dev/tty` 会静默失败，在某些环境下通知可能不会出现。详见 [可靠地解析终端设备](#可靠地解析终端设备)。

### 3. 保存并生效
保存文件后，配置会自动生效。无需重启 Claude Code。

## 技术细节

### 通知机制
- `\e]9;...\e\\` 是 ghostty 终端的桌面通知 escape 序列
- 该序列向 ghostty 发送一个桌面通知，显示指定的消息
- 点击通知会跳转到 ghostty 窗口
- `> /dev/$(ps -o tty= -p $PPID | tr -d ' ')` 将输出重定向到 ghostty 正在读取的终端设备（详见下文）

### 可靠地解析终端设备
只有当 escape 序列被写入 ghostty 所连接的 PTY 时，才会触发桌面通知。推荐命令会动态解析该设备：
- `$PPID` 是 Claude Code 的进程 ID——即运行该 hook 命令的父进程
- `ps -o tty= -p $PPID` 会打印该进程所连接的终端（tty），例如 `ttys003`；结尾的 `=` 用于隐藏列标题
- `tr -d ' '` 去除 `ps` 输出中的填充空格
- 结果加上 `/dev/` 前缀，得到形如 `/dev/ttys003` 的路径

**为什么不直接用 `/dev/tty`？** `/dev/tty` 始终指向*当前*进程的控制终端。当 hook 命令在没有自身控制终端的情况下运行时，打开 `/dev/tty` 会失败并报 `No such device or address`，通知被静默丢弃。解析父进程的 tty 会直接写入 ghostty 的 PTY，因此通知能在更多执行场景下正常工作。

### 自定义通知消息
你可以修改消息内容来自定义通知：
```json
"command": "printf '\\e]9;你的自定义消息\\e\\\\' > /dev/$(ps -o tty= -p $PPID | tr -d ' ')"
```

### 触发时机
- `Stop` hook 在 Claude Code 任务执行完成时触发
- 无论任务成功还是失败都会触发

## 验证方法

1. 运行一个 Claude Code 任务：
   ```bash
   claude "帮我列出当前目录的文件"
   ```

2. 任务完成后，ghostty 会显示桌面通知："Claude Code 任务执行完成"

## 完整配置示例

查看 [settings.example.json](settings.example.json) 获取完整的配置文件示例。

## 注意事项

- 此配置仅适用于 ghostty 终端
- 其他终端可能使用不同的通知机制
- 确保你的 ghostty 版本支持桌面通知功能

## 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。