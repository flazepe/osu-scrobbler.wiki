## Linux

You can configure the program to run automatically when your system starts by utilizing an init system.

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

## Windows

You can configure the program to run automatically when Windows starts.

### Option 1: Run with Terminal (Visible) (Recommended)

This method keeps the terminal window open, which is useful if you want to monitor logs.

1. Right-click `osu-scrobbler.exe` and select **Create shortcut**.
2. Press `Win + R` on your keyboard, type `shell:startup`, and press Enter.
3. Move the newly created shortcut into the Startup folder that opens.

### Option 2: Run in Background (Hidden)

This method runs the scrobbler silently without a visible terminal window.

1. Create a file named `launch_hidden.vbs` in the same folder as `osu-scrobbler.exe` with this as the content:

```vbs
Set WshShell = CreateObject("WScript.Shell")
Set FSO = CreateObject("Scripting.FileSystemObject")
CurrentDir = FSO.GetParentFolderName(WScript.ScriptFullName)
WshShell.CurrentDirectory = CurrentDir
WshShell.Run Chr(34) & CurrentDir & "\osu-scrobbler.exe" & Chr(34), 0
Set WshShell = Nothing
Set FSO = Nothing
```

2. Right-click `launch_hidden.vbs` and select **Create shortcut**.
3. Press `Win + R` on your keyboard, type `shell:startup`, and press Enter.
4. Move the newly created shortcut into the Startup folder that opens.

