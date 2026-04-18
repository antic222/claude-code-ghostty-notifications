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
在配置文件的 `hooks` 部分添加以下内容：
```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "printf '\\e]9;Claude Code 任务执行完成\\e\\\\' > /dev/tty"
          }
        ]
      }
    ]
  }
}
```

### 3. 保存并生效
保存文件后，配置会自动生效。无需重启 Claude Code。

## 技术细节

### 通知机制
- `\e]9;...\e\\` 是 ghostty 终端的桌面通知 escape 序列
- 该序列向 ghostty 发送一个桌面通知，显示指定的消息
- 点击通知会跳转到 ghostty 窗口
- `> /dev/tty` 将输出重定向到当前终端设备

### 自定义通知消息
你可以修改消息内容来自定义通知：
```json
"command": "printf '\\e]9;你的自定义消息\\e\\\\' > /dev/tty"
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