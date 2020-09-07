| Item                          | Description                      |
| ----------------------------- | -------------------------------- |
| [cmd_duration](#cmd_duration) | duration of the last run command |
| [context](#context)           | user@hostname in ssh or root     |
| [git_prompt](#git_prompt)     | git repository status            |
| [jobs](#jobs)                 | presence of background jobs      |
| [nvm](#nvm)                   | node version manager             |
| [os](#os)                     | current operating system         |
| [prompt_char](#prompt_char)   | prompt symbol;turns red on error |
| [pwd](#pwd)                   | current directory                |
| [rust](#rust)                 | rust version number              |
| [status](#status)             | exit code of the last command    |
| [time](#time)                 | current time                     |
| [virtual_env](#virtual_env)   | python virtual environment       |
| newline                       | new line                         |

### cmd_duration

| Variable  | Description                                                        | Type    |
| --------- | ------------------------------------------------------------------ | ------- |
| bg_color  | background color of the cmd_duration item                          | color   |
| color     | color of the cmd_duration item                                     | color   |
| decimals  | number of decimals to display after the seconds place              | integer |
| threshold | number of milliseconds that duration must exceed to produce output | integer |

### context

| Variable       | Description                                            | Type    |
| -------------- | ------------------------------------------------------ | ------- |
| always_display | display context when not in SSH or root user           | boolean |
| bg_color       | background color of the context item                   | color   |
| default_color  | color of the context item when not in SSH or root user | color   |
| root_color     | color of the context item when the user is root        | color   |
| ssh_color      | color of the context item when in SSH                  | color   |

### git_prompt

Most of Tide's git capabilities are inherited from fish's built-in [fish_git_prompt][]. Modify those variables to configure tide's git prompt.

| Variable | Description                      | Type  |
| -------- | -------------------------------- | ----- |
| bg_color | background color of the git_item | color |

### jobs

| Variable | Description                                      | Type    |
| -------- | ------------------------------------------------ | ------- |
| bg_color | background color of jobs item                    | color   |
| color    | color of jobs item                               | color   |
| icon     | string to display when there are background jobs | string  |
| verbose  | print number of jobs                             | boolean |

### nvm

| Variable     | Description                                                                                                                                                                                          | Type    |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| bg_color     | background color of nvm item                                                                                                                                                                         | color   |
| color        | color of nvm item                                                                                                                                                                                    | color   |
| default_node | treated as the "system" version of node. The nvm item doesn't display when this version is active. This variable is useful for users of [nvm.fish][], which has no conception of a "system" version. | boolean |
| icon         | icon for the nvm item                                                                                                                                                                                | string  |

### os

| Variable    | Description                                                | Type    |
| ----------- | ---------------------------------------------------------- | ------- |
| bg_color    | background color of os item                                | color   |
| color       | color of os item                                           | color   |
| use_nearest | use the icon of a similar distro if yours isn't recognized | boolean |

### prompt_char

| Variable      | Description                                            | Type   |
| ------------- | ------------------------------------------------------ | ------ |
| bg_color      | background color of prompt_char item                   | color  |
| failure_color | color when the last command exited with a code >0      | color  |
| icon          | string for the prompt_char item to display             | string |
| success_color | color when the last command completed with a code of 0 | color  |

### pwd

| Variable             | Description                                                       | Type    |
| -------------------- | ----------------------------------------------------------------- | ------- |
| anchors              | directories that are displayed in bold and immune to truncation   | list    |
| bg_color             | background color of pwd item                                      | color   |
| color_anchors        | color of anchor directories                                       | color   |
| color_dirs           | color of normal directories                                       | color   |
| color_truncated_dirs | color of truncated directories                                    | color   |
| max_dirs             | max number of directories to display, 0 or less equals unlimited  | integer |
| truncate_margin      | start truncating when pwd is this many columns from terminal edge | integer |
| unwritable_icon      | symbol to display when the directory is not writable by the user  | string  |

### rust

| Variable        | Description                                                 | Type    |
| --------------- | ----------------------------------------------------------- | ------- |
| bg_color        | background color of rust item                               | color   |
| color           | color of rust item                                          | color   |
| icon            | icon to display next to the rust version                    | string  |
| verbose_version | Cut off -suffixes from version. "v1.30.0-beta" vs "v1.30.0" | boolean |

### status

| Variable       | Description                                                     | Type    |
| -------------- | --------------------------------------------------------------- | ------- |
| always_display | display the status regardless of success or simple failure      | boolean |
| failure_color  | color of failed status                                          | color   |
| failure_icon   | symbol to display when the last command failed >1               | string  |
| success_color  | color of successful status                                      | color   |
| success_icon   | symbol to display when the last command in a pipeline succeeded | string  |

### time

| Variable | Description         | Type   |
| -------- | ------------------- | ------ |
| color    | color of time item  | color  |
| format   | format of time item | string |

### virtual_env

| Variable     | Description                                                                                                                            | Type   |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| color        | color of virtual_env item                                                                                                              | color  |
| display_mode | Options are venvName and projectName. venvName is the virtual env directory, most often .venv. projectName is the directory above that | string |
| icon         | icon to display in front of virtual_env item                                                                                           | string |

[fish_git_prompt]: https://fishshell.com/docs/current/cmds/fish_git_prompt.htmls
[nvm.fish]: https://github.com/jorgebucaran/nvm.fish
