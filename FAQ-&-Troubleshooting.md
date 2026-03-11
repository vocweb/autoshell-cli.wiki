Common questions and solutions for AutoShell.

## General Questions

### What is AutoShell?

AutoShell is an open-source CLI tool for scheduling and automating shell commands. It's designed for solo developers who want to run AI coding agents (Claude, Aider, Cursor CLI, etc.) overnight while they sleep.

**AutoShell is NOT an AI agent.** It's a scheduler that launches your AI agents on a schedule, handles their interactive prompts, recovers from rate limits, and notifies you when done.

### How do I install it?

```bash
npm install -g autoshell
```

Requires Node.js >= 22.0.0.

### Is it free?

Yes. AutoShell is completely free and open source under the [Apache-2.0 license](https://opensource.org/licenses/Apache-2.0).

### What platforms are supported?

| Platform | Scheduler | Status |
|----------|-----------|--------|
| macOS | launchd (plist + launchctl) | Full support |
| Linux | systemd (service + timer units) | Full support |
| Windows | Task Scheduler (schtasks) | Full support |

### Can I use it with AI agents?

Yes! AutoShell has built-in support for 10 AI coding agents with rate limit detection and auto-resume:

Claude Code, Aider, Cursor CLI, GitHub Copilot, Plandex, Continue CLI, OpenCode, Cody CLI, Gemini CLI, and Goose.

## Troubleshooting

### Tasks Not Running During Sleep/Wake

If your machine sleeps at the scheduled task time, behavior depends on your OS:

- **macOS**: launchd automatically runs missed tasks on wake (built-in, no config needed)
- **Linux**: systemd catches up on wake via `Persistent=true` (built-in, no config needed)
- **Windows**: Task Scheduler skips missed tasks unless `StartWhenAvailable` is enabled manually

#### macOS Sleep Tip

To ensure scheduled tasks run overnight without interruption:

1. Open **System Settings** → **Energy Saver**
2. Under "Power Adapter" or "Battery", find **"Prevent automatic sleeping when display is off"**
3. Toggle **ON** if you want tasks to run while your machine sleeps

This prevents your Mac from sleeping during scheduled task times, ensuring reliable execution.

### Task Fails with "Missing script path"

```
Error: Task "My Task" has invalid configuration:
  - scriptPath: Missing script path — task may need to be reinstalled

Try reinstalling: autoshell install <config-file> --force
```

This happens when the generated script was deleted or moved. Reinstall the task:

```bash
autoshell install my-task.yaml --force
```

### Interactive Program Hangs

If your interactive program (Claude, Aider, etc.) seems stuck:

1. **Check auto_responses** — ensure your patterns match the actual prompts
2. **Check match type** — `substring` is case-insensitive, `regex` is case-sensitive
3. **Check logs** — `autoshell logs "My Task" -f` to see live output
4. **Test manually first** — `autoshell run "My Task"` to verify before scheduling

### Rate Limit Not Detected

If AutoShell doesn't detect rate limits:

1. **Check preset** — ensure you're using the correct preset for your AI agent
2. **Check custom pattern** — if using `detect_pattern`, test your regex against actual output
3. **Check logs** — rate limit detection events are logged with timestamps

### Notifications Not Sending

1. **Verify webhook URL** — test with `curl` directly
2. **Check environment variables** — ensure `${SLACK_WEBHOOK_URL}` etc. are set
3. **Check `on_success`/`on_failure`** — notifications only send for enabled events

### Known Limitations

- **Cron on Windows**: Cron-type schedules are converted to the nearest schtasks equivalent
- **Interactive on Windows**: PTY support requires `node-pty`; falls back to `child_process.spawn`
- **launchd once**: macOS launchd does not natively support one-time schedules; implemented via StartCalendarInterval
- **Unicode task names**: Non-ASCII characters are stripped from task IDs (file names use kebab-case)
- **Concurrent installs**: Installing the same task concurrently may cause race conditions

## Still Need Help?

- **GitHub Issues**: [github.com/vocweb/autoshell-cli/issues](https://github.com/vocweb/autoshell-cli/issues)
- **Discussions**: [github.com/vocweb/autoshell-cli/discussions](https://github.com/vocweb/autoshell-cli/discussions)
- **Email**: [chutien@gmail.com](mailto:chutien@gmail.com)