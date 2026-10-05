# Module: Network

Shows the active interface name. Clicking toggles between the normal format
and live up/down speeds (KB/s below 1MB/s, MB/s otherwise).

```jsonc
"modules-right": ["network"],

"network": {
    "format": "󰈀 {ifname}",
    "format-alt": "↓{down} ↑{up}"
}
```

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `format` | string | `{ifname}` | Normal format |
| `format-alt` | string | — | Speed format; toggled by left click |
| `interval` | int (s) | global `sys-interval` | Refresh interval override; larger values smooth the speed reading |

## Placeholders

| Placeholder | Description |
| --- | --- |
| `{}` / `{ifname}` | Active interface name |
| `{down}` | Current download speed (alt format only) |
| `{up}` | Current upload speed (alt format only) |

## Styling

```css
#network {
    background: linear-gradient(to top, #b8bb26, mix(#b8bb26, #fbf1c7, 0.3));
    color: #1b1a1a;
}
```
