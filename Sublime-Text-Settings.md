## Preferences.sublime-settings User
```
{
    "font_size": 13,
    "ignored_packages":
    [
        "Vintage"
    ],
    "translate_tabs_to_spaces": true,
    "word_wrap": true
}
```

## Preferences.sublime-keymap User
```
[
    { "keys": ["ctrl+v"], "command": "paste_and_indent" },
    { "keys": ["ctrl+shift+v"], "command": "paste" },
    { "keys": ["ctrl+shift+keypad3"], "command": "toggle_setting", "args": {"setting": "word_wrap"}}
]
```