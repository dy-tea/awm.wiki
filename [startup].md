# In the `[startup]` section of the wiki:
- Showcasing a complete startup config
- Selecting a renderer
- Enabling/Disabling the IPC server
- Executing commands alongside with the compositor
- Setting Environment Variables

## A complete config using with this guide:
```toml
[startup]
renderer = "auto"
ipc = true
exec = [
    "hyprpaper",
    "waybar"
]

[[startup.env]]
MOZ_ENABLE_WAYLAND = 1
ELECTRON_OZONE_PLATFORM_HINT = "wayland"
```

## Selecting a renderer:
Renderer can be selected via `renderer = "value"` where the value must be in quotes and can be set to `auto`, `gles2`, `pixman` or `vulkan`

- `auto` picks `gles2` - the default
- `gles2` is the default renderer that the compositor uses - OpenGL ES
- `vulkan` can be problematic, but might fix some Nvidia issues like flickering - needs testing
- `pixman` is not recommended as it is software rendering - can be useful for debugging and sanity checks, but is very slow

Example:
```toml
[startup]
renderer = "gles2"
```

## Enabling/Disabling the IPC server:
The IPC server is enabled by default, it can be set via the `ipc = value` where value can be set to `true` or `false`

Its recommended that u leave it on, it enables you to use awmsg and getting some useful info, both for bug reporting and debugging. The IPC might also be used for a waybar workspaces module in the future (currently not planned).

```toml
[startup]
ipc = true
```

## Execute commands alongside with the compositor:
To execute commands we use the `exec` array, it can be set with `exec = ["value1", "value2", "value3"]` the values must be in quotes and can be any program/script that u wish to start with the compositor. 

This can also be multi lined:
```toml
[startup]
exec = [
    "hyprpaper",
    "waybar",
    "~/some_script.sh"
]
```

## Setting Environment Variables
Settings environment variables can be done in two ways, both of them can be multi lined for easier readability:

The `ENV_VAR_NAME_1` showcases how to set a string value and `ENV_VAR_NAME_2` showcases how to set an integer.

### 1st Way
This is the recommended AWM way.

```toml
[[startup.env]]
ENV_VAR_NAME_1 = "value1"
ENV_VAR_NAME_2 = 0
```

### 2nd Way
This way doesnt look as good as the 1st way.

```toml
[startup]
env = [ 
    {ENV_VAR_NAME_1 = "value1" },
    {ENV_VAR_NAME_2 = 0 }
]
```