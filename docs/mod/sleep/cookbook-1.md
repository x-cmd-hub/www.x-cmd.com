---
url: /mod/sleep/cookbook-1.md
---

# Scheduled Tasks Without Crontab | x sleep

Need to run a task on a recurring basis but dread configuring Crontab? The syntax is confusing and easy to get wrong.

`x sleep` is a recurring task tool from x-cmd. **No Crontab needed** - one command handles your recurring tasks.

## Quick Start

```bash
# Run command every 5 seconds
x sleep schd -i 5s -- echo "tick"

# Run command every 5 seconds, stop after 10 executions
x sleep schd -i 5s -n 10 -- echo "tick"

# Run backup script every hour
x sleep schd -i 1h -- backup.sh
```

- Press `Ctrl + C` to stop the recurring task.
- Time format: `s` (seconds), `m` (minutes), `h` (hours), `d` (days)

## Common Use Cases

### Use Case 1: Recurring Reminder (Every 25 minutes)

```bash
x sleep schd -i 25m -- say "Take a break"
```

:::tip
macOS users: The `say` command can give you voice reminders to take a break!
:::

### Use Case 2: Loop Testing (Every 10 seconds)

```bash
x sleep schd -i 10s -n 5 -- make test
```

`-n 5` means stop automatically after 5 executions.

### Use Case 3: Monitor Logs (Every second)

```bash
x sleep schd -i 1s -- tail -n 10 /var/log/system.log
```

## Comparison with Crontab

| Requirement | Crontab | x sleep schd |
|-------------|---------|--------------|
| Every 5 seconds | ❌ Not supported | `x sleep schd -i 5s cmd` |
| Every minute | `* * * * * cmd` | `x sleep schd -i 1m cmd` |
| Every hour | `0 * * * * cmd` | `x sleep schd -i 1h cmd` |
| Daily at midnight | `0 0 * * * cmd` | `x sleep schd -i 1d cmd` |

## FAQ

### Q: What's the difference from Crontab?

Main differences:
- **Simpler**: No need to remember complex time syntax
- **Second-level**: Crontab's minimum unit is minutes, schd supports seconds
- **Temporary**: No config file editing needed, great for temporary tasks
- **Stoppable**: Press Ctrl+C anytime to stop, Crontab requires manual removal

### Q: Will the task stop if I close the window?

Yes, it will stop. `x sleep schd` runs as a foreground process and terminates when the window closes. To run in the background, combine with `nohup`:

```bash
nohup x-cmd sleep schd -i 1h -- backup.sh &
```
