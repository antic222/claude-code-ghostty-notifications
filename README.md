# Configure Claude Code Completion Notifications in ghostty

English | [中文](README_CN.md)

## Overview

This configuration demonstrates how to send desktop notifications through ghostty terminal when Claude Code tasks are completed. Claude Code supports a hooks mechanism that can execute custom commands when specific events occur.

![Example screenshot: Claude Code notification in ghostty](example.png)

## Configuration Steps

### 1. Edit Configuration File
Open or create Claude Code's configuration file:
```bash
vim ~/.claude/settings.json
```

### 2. Add Stop Hook Configuration
Add the following content to the `hooks` section of the configuration file. This is the **recommended** command — it resolves the terminal device dynamically and keeps working even when the hook process has no controlling terminal of its own:
```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "printf '\\e]9;Claude Code Task completed\\e\\\\' > /dev/$(ps -o tty= -p $PPID | tr -d ' ')"
          }
        ]
      }
    ]
  }
}
```

> **Simpler alternative:** if your hook always runs with a controlling terminal, you can redirect straight to `/dev/tty`:
> ```json
> "command": "printf '\\e]9;Claude Code Task completed\\e\\\\' > /dev/tty"
> ```
> It is shorter, but writing to `/dev/tty` fails silently when the process has no controlling terminal, so the notification may not appear in some setups. See [Resolving the Terminal Device Reliably](#resolving-the-terminal-device-reliably) for details.

### 3. Save and Apply
After saving the file, the configuration will take effect automatically. No need to restart Claude Code.

## Technical Details

### Notification Mechanism
- `\e]9;...\e\\` is ghostty terminal's desktop notification escape sequence
- This sequence sends a desktop notification to ghostty displaying the specified message
- Clicking the notification will jump to the ghostty window
- `> /dev/$(ps -o tty= -p $PPID | tr -d ' ')` redirects the output to the terminal device that ghostty is reading (see below)

### Resolving the Terminal Device Reliably
The escape sequence only triggers a desktop notification if it is written to the PTY that ghostty is attached to. The recommended command resolves that device dynamically:
- `$PPID` is the process ID of Claude Code — the parent process that runs the hook command
- `ps -o tty= -p $PPID` prints the terminal (tty) attached to that process, e.g. `ttys003`; the trailing `=` suppresses the column header
- `tr -d ' '` strips any padding whitespace from the `ps` output
- The result is prefixed with `/dev/`, yielding a path like `/dev/ttys003`

**Why not just use `/dev/tty`?** `/dev/tty` always refers to the controlling terminal of the *current* process. When a hook command runs without its own controlling terminal, opening `/dev/tty` fails with `No such device or address` and the notification is silently dropped. Resolving the parent process's tty writes to ghostty's PTY directly, so notifications keep working across more execution contexts.

### Custom Notification Messages
You can customize the notification by modifying the message content:
```json
"command": "printf '\\e]9;Your custom message\\e\\\\' > /dev/$(ps -o tty= -p $PPID | tr -d ' ')"
```

### Trigger Timing
- The `Stop` hook triggers when Claude Code task execution is completed
- Triggers regardless of whether the task succeeds or fails

## Verification Method

1. Run a Claude Code task:
   ```bash
   claude "Help me list files in the current directory"
   ```

2. After the task completes, ghostty will display a desktop notification: "Claude Code Task completed"

## Complete Configuration Example

Check [settings.example.json](settings.example.json) for the complete configuration file example.

## Notes

- This configuration only works with ghostty terminal
- Other terminals may use different notification mechanisms
- Ensure your ghostty version supports desktop notification functionality

## License

This project uses the MIT License - see the [LICENSE](LICENSE) file for details.