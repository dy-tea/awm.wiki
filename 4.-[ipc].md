# In the [startup] section of the wiki:
- Enable/Disable the IPC Server
- Enable/Disable the IPC Spawn command

## A complete config using with this guide:
```toml
[ipc]
enabled = true
spawn = true
```

## Enabling/Disabling the IPC server:
The IPC server is enabled by default, it can be set via the `enabled = value` where value can be set to `true` or `false`
```toml
[ipc]
enabled = true
```
Its recommended that you leave it on, it enables you to use awmsg and getting some useful info, both for bug reporting and debugging. The IPC might also be used for a waybar workspaces module in the future (currently not planned).

## Enabling/Disabling the IPC Spawn command
The IPC spawn command is enabled by default, it can be set via `spawn = value` where value can be set to `true` or `false`
```toml
[ipc]
spawn = true
```
To use it: `awmsg spawn <command>`

