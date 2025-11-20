# Linux

### systemd Service Example

```ini
[Unit]
Description=osu-scrobbler
After=network.target
Wants=network-online.target

[Service]
Restart=always
RestartSec=10
ExecStart=/path/to/osu-scrobbler/executable
Environment=OSU_SCROBBLER_CONFIG_PATH=/path/to/osu-scrobbler/config.toml

[Install]
WantedBy=multi-user.target
```
