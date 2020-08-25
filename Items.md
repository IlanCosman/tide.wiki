| Item                          | Description                      |
| ----------------------------- | -------------------------------- |
| [cmd_duration](#cmd_duration) | duration of the last run command |
| [context](#context)           | user@hostname in ssh or root     |
| [git_prompt](#git_prompt)     | git repository status            |
| [jobs](#jobs)                 | presence of background jobs      |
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
| color     | color of the cmd_duration item                                     | color   |
| decimals  | number of decimals to display after the seconds place              | integer |
| threshold | number of milliseconds that duration must exceed to produce output | integer |
| bg_color  | background color of the cmd_duration item                          | color   |

### context

| Variable       | Description                                            | Type    |
| -------------- | ------------------------------------------------------ | ------- |
| ssh_color      | color of the context item when in SSH                  | color   |
| root_color     | color of the context item when the user is root        | color   |
| always_display | display context when not in SSH or root user           | boolean |
| default_color  | color of the context item when not in SSH or root user | color   |
| bg_color       | background color of the context item                   | color   |

### git_prompt

Most of Tide's git capabilities are inherited from fish's built-in [fish_git_prompt][]. Modify those variables to configure tide's git prompt.

| Variable | Description                      | Type  |
| -------- | -------------------------------- | ----- |
| bg_color | background color of the git_item | color |

### jobs

| Variable | Description                                      | Type    |
| -------- | ------------------------------------------------ | ------- |
| icon     | string to display when there are background jobs | string  |
| verbose  | print exact number of jobs                       | boolean |
| color    | color of jobs item                               | color   |
| bg_color | background color of jobs item                    | color   |

### os

| Variable    | Description                                                | Type    |
| ----------- | ---------------------------------------------------------- | ------- |
| use_nearest | use the icon of a similar distro if yours isn't recognized | boolean |
| color       | color of os item                                           | color   |
| bg_color    | background color of os item                                | color   |

### prompt_char

| Variable      | Description                                            | Type   |
| ------------- | ------------------------------------------------------ | ------ |
| success_color | color when the last command completed with a code of 0 | color  |
| failure_color | color when the last command exited with a code >0      | color  |
| icon          | string for the prompt_char item to display             | string |
| bg_color      | background color of prompt_char item                   | color  |

### pwd

| Variable             | Description                                                       | Type    |
| -------------------- | ----------------------------------------------------------------- | ------- |
| anchors              | directories that are displayed in bold and immune to truncation   | list    |
| color_anchors        | color of anchor directories                                       | color   |
| truncate_margin      | start truncating when pwd is this many columns from terminal edge | integer |
| color_truncated_dirs | color of truncated directories                                    | color   |
| max_dirs             | max number of directories to display, 0 or less equals unlimited  | integer |
| color_dirs           | color of normal directories                                       | color   |
| unwritable_icon      | symbol to display when the directory is not writable by the user  | string  |
| bg_color             | background color of pwd item                                      | color   |

### rust

| Variable        | Description                                                 | Type    |
| --------------- | ----------------------------------------------------------- | ------- |
| verbose_version | Cut off -suffixes from version. "v1.30.0-beta" vs "v1.30.0" | boolean |
| icon            | icon to display next to the rust version                    | string  |
| color           | color of rust item                                          | color   |
| bg_color        | background color of rust item                               | color   |

### status

| Variable       | Description                                                     | Type    |
| -------------- | --------------------------------------------------------------- | ------- |
| success_icon   | symbol to display when the last command in a pipeline succeeded | string  |
| success_color  | color of successful status                                      | color   |
| failure_icon   | symbol to display when the last command failed >1               | string  |
| failure_color  | color of failed status                                          | color   |
| always_display | display the status regardless of success or simple failure      | boolean |

### time

| Variable | Description         | Type   |
| -------- | ------------------- | ------ |
| color    | color of time item  | color  |
| format   | format of time item | string |

### virtual_env

| Variable     | Description                                                                                                                            | Type   |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| color        | color of virtual_env item                                                                                                              | color  |
| icon         | icon to display in front of virtual_env item                                                                                           | string |
| display_mode | Options are venvName and projectName. venvName is the virtual env directory, most often .venv. projectName is the directory above that | string |

[fish_git_prompt]: https://fishshell.com/docs/current/cmds/fish_git_prompt.htmls
