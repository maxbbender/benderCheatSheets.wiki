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
    { "keys": ["ctrl+shift+keypad3"], "command": "toggle_setting", "args": {"setting": "word_wrap"}},
    { "keys": ["keypad9"], "command": "close_all" },
]
```

## Project Settings
```
{
	"build_systems":
	[
		{
			"file_regex": "^[ ]*File \"(...*?)\", line ([0-9]*)",
			"name": "Anaconda Python Builder",
			"selector": "source.python",
			"shell_cmd": "\"python\" -u \"$file\""
		}
	],
	"folders":
	[
		{
			"path": "/home/benderm/Github/nexnest"
		}
	],
	"settings":
	{
		"autoformat_ignore":
		[
			"E309",
			"E501",
                        "W292",
                        "E712"
		],
		"complete_parameters": true,
		"pep8_ignore":
		[
			"E309",
			"E501",
                        "W292",
                        "E712"
		],
		"tab_size": 4,
		"translate_tab_to_spaces": true,
                "ensure_newline_at_eof_on_save": true
	}
}
```