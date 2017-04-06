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
			"path": "/Users/maxbender/Documents/GitHub/nexnest"
		}
	],
	"settings":
	{
		"pep8_ignore":
	    [
	        "E309",
	        "E501"
	    ],
	    "autoformat_ignore":
	    [
	        "E309",
                "E501"
	    ],

	}
}
```