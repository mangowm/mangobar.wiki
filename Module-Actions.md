# Module Actions

Actions are configured through each module's `on-click` / `on-click-middle` /
`on-click-right` / `on-scroll-up` / `on-scroll-down` fields.

| Command | Behavior |
| --- | --- |
| `@view` | Switch to a tag over IPC (tags module) |
| `@toggle` | Toggle a tag over IPC (tags module) |
| `@ipc:xxx` | Send `xxx` verbatim over the compositor IPC socket |
| anything else | Run via `/bin/sh -c` |

## Example

```jsonc
"layout": {
    "format": "{}"
},
"window": {
    "format": "{}",
    "on-click": "bash ~/.config/mango/scripts/screenshot.sh",
    "on-click-right": "python /home/wrq/tool/ocr.py"
},
"workspaces": {
    "on-click": "activate",
    "on-click-right": "toggle",
    "on-scroll-up": "mmsg dispatch viewtoleft_have_client",
    "on-scroll-down": "mmsg dispatch viewtoright_have_client"
}
```

## IPC

`@ipc:` commands are useful for controlling the compositor directly, e.g.

```jsonc
"tags": {
    "on-click": "activate",
    "on-click-right": "toggle"
}
```

The special `activate` / `toggle` values are translated to the mangowm IPC
commands `@view` and `@toggle` respectively.
