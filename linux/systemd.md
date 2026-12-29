# Systemd cheat sheet

- `journalctl -u service -f`
- `systemctl list-timers --all`

## Testing

Keep config local; pass `--timeout 10` or `--quiet` to override defaults.
