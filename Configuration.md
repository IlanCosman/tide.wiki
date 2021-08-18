# This page is not yet up to date for version 5.0

The following sections contain tables of variable names, their descriptions, and their types, organized alphabetically.

| Type    | Description                                |
| ------- | ------------------------------------------ |
| boolean | string `true` or `false`                   |
| color   | argument that [`set_color`][] would accept |
| integer | number without decimals                    |
| list    | collection of other types                  |
| string  | sequence of characters                     |

Variables in these sections will be denoted as `foo_bar` but will actually be `tide_<INSERT HEADER>_foo_bar`.

You can take a look at the default configurations in `~/.config/fish/functions/tide/configure/configs` for inspiration.

You can modify variables using `set --universal` from the command line or `set --global` in your `config.fish` file.

## Prompt Variables

### prompt

| Variable                   | Description                                                                                   | Type    |
| -------------------------- | --------------------------------------------------------------------------------------------- | ------- |
| add_newline_before         | print an empty line before the prompt                                                         | boolean |
| color_frame_and_connection | color of frame and prompt connection                                                          | color   |
| color_separator_same_color | color of the separator between items with the same background color                           | color   |
| icon_connection            | repeated symbol that spans gap between left and right sides of prompt                         | string  |
| min_cols                   | if using one-line prompt, Tide attempts to have at least this many columns for you to type in | integer |
| pad_items                  | if true, add a space before and after each item                                               | boolean |

### left_prompt

| Variable             | Description                                               | Type    |
| -------------------- | --------------------------------------------------------- | ------- |
| frame_enabled        | display the left prompt frame                             | boolean |
| items                | order of items to print in the left prompt                | list    |
| prefix               | string to put at the beginning the left prompt            | string  |
| separator_diff_color | string to separate items with different background colors | string  |
| separator_same_color | string to separate items with the same background color   | string  |
| suffix               | string to put at the end of the left prompt               | string  |

### right_prompt

| Variable             | Description                                               | Type    |
| -------------------- | --------------------------------------------------------- | ------- |
| frame_enabled        | display the right prompt frame                            | boolean |
| items                | order of items to print in the right prompt               | list    |
| prefix               | string to put at the beginning the right prompt           | string  |
| separator_diff_color | string to separate items with different background colors | string  |
| separator_same_color | string to separate items with the same background color   | string  |
| suffix               | string to put at the end of the right prompt              | string  |

## Items

These can be added to `tide_left_prompt_items` or `tide_right_prompt_items`. For example, to add `context` to the far left of your left prompt:

```console
set --universal tide_left_prompt_items context $tide_left_prompt_items
```

| Item                          | Description                          |
| ----------------------------- | ------------------------------------ |
| [character](#character)       | prompt symbol; turns red on error    |
| [chruby](#chruby)             | ruby version number using chruby     |
| [cmd_duration](#cmd_duration) | duration of the last run command     |
| [context](#context)           | user@hostname in ssh or root         |
| [git](#git)                   | git repository status                |
| [go](#go)                     | go version                           |
| [jobs](#jobs)                 | presence of background jobs          |
| [kubectl](#kubectl)           | current kubernetes cluster/namespace |
| [node](#node)                 | node version number                  |
| [os](#os)                     | current operating system             |
| [pwd](#pwd)                   | current directory                    |
| [php](#php)                   | php version                          |
| [rustc](#rustc)               | rustc version                        |
| [shlvl](#shlvl)               | current level of nested shells       |
| [status](#status)             | exit code of the last command        |
| [time](#time)                 | current time                         |
| [vi_mode](#vi_mode)           | vi bind mode display                 |
| [virtual_env](#virtual_env)   | python virtual environment           |
| newline                       | new line                             |

## character

| Variable        | Description                                                | Type   |
| --------------- | ---------------------------------------------------------- | ------ |
| bg_color        | background color of character item                         | color  |
| color           | color when last command completed with exit code 0         | color  |
| color_failure   | color when last command exited with exit code >0           | color  |
| icon            | icon for when using normal binding or insert in vi binding | string |
| vi_icon_default | vi default bind mode icon                                  | string |
| vi_icon_replace | vi replace bind mode icon                                  | string |
| vi_icon_visual  | vi visual bind mode icon                                   | string |

## chruby

| Variable | Description                                | Type   |
| -------- | ------------------------------------------ | ------ |
| bg_color | background color of chruby item            | color  |
| color    | color of chruby item                       | color  |
| icon     | icon to display next to the chruby version | string |

## cmd_duration

| Variable  | Description                                                        | Type    |
| --------- | ------------------------------------------------------------------ | ------- |
| bg_color  | background color of the cmd_duration item                          | color   |
| color     | color of the cmd_duration item                                     | color   |
| decimals  | number of decimals to display after the seconds place              | integer |
| icon      | icon for the cmd_duration item                                     | string  |
| threshold | number of milliseconds that duration must exceed to produce output | integer |

## context

| Variable       | Description                                            | Type    |
| -------------- | ------------------------------------------------------ | ------- |
| always_display | display context when not in SSH or root user           | boolean |
| bg_color       | background color of the context item                   | color   |
| color_default  | color of the context item when not in SSH or root user | color   |
| color_root     | color of the context item when the user is root        | color   |
| color_ssh      | color of the context item when in SSH                  | color   |

## git

| Variable          | Description                                                            | Type   |
| ----------------- | ---------------------------------------------------------------------- | ------ |
| bg_color          | default background color of the git_item                               | color  |
| bg_color_unstable | background color when repository has dirty, staged, or untracked files | color  |
| bg_color_urgent   | background color when repository has conflicts or ongoing operations   | color  |
| color_branch      | color of branch/SHA                                                    | color  |
| color_conflicted  | color of conflicted files number                                       | color  |
| color_dirty       | color of dirty files number                                            | color  |
| color_operation   | color of the current operation                                         | color  |
| color_staged      | color of staged files number                                           | color  |
| color_stash       | color of stashes number                                                | color  |
| color_untracked   | color of untracked files number                                        | color  |
| color_upstream    | color of upstream behind/ahead numbers                                 | color  |
| icon              | icon of the git item, colored same as branch                           | string |

## go

| Variable | Description                 | Type   |
| -------- | --------------------------- | ------ |
| bg_color | background color of go item | color  |
| color    | color of go item            | color  |
| icon     | go icon                     | string |

## jobs

| Variable | Description                                      | Type   |
| -------- | ------------------------------------------------ | ------ |
| bg_color | background color of jobs item                    | color  |
| color    | color of jobs item                               | color  |
| icon     | string to display when there are background jobs | string |

## kubectl

| Variable | Description                      | Type   |
| -------- | -------------------------------- | ------ |
| bg_color | background color of kubectl item | color  |
| color    | color of kubectl item            | color  |
| icon     | icon for the kubectl item        | string |

## node

| Variable | Description                   | Type   |
| -------- | ----------------------------- | ------ |
| bg_color | background color of node item | color  |
| color    | color of node item            | color  |
| icon     | icon for the node item        | string |

## os

| Variable | Description                 | Type  |
| -------- | --------------------------- | ----- |
| bg_color | background color of os item | color |
| color    | color of os item            | color |

## php

| Variable | Description                  | Type   |
| -------- | ---------------------------- | ------ |
| bg_color | background color of php item | color  |
| color    | color of php item            | color  |
| icon     | icon for the php item        | string |

## pwd

| Variable             | Description                                                                                    | Type   |
| -------------------- | ---------------------------------------------------------------------------------------------- | ------ |
| bg_color             | background color of pwd item                                                                   | color  |
| color_anchors        | color of anchor directories. These directories are displayed in bold and immune to truncation. | color  |
| color_dirs           | color of normal directories                                                                    | color  |
| color_truncated_dirs | color of truncated directories                                                                 | color  |
| icon                 | default icon for pwd item                                                                      | string |
| icon_home            | icon when the the current directory is the user's HOME                                         | string |
| icon_unwritable      | icon when the directory is not writable by the user                                            | string |
| markers              | if a directory contains any of these files/directories, it will be anchored                    | list   |

## rustc

| Variable | Description                              | Type   |
| -------- | ---------------------------------------- | ------ |
| bg_color | background color of rust item            | color  |
| color    | color of rust item                       | color  |
| icon     | icon to display next to the rust version | string |

## shlvl

Note: this module is disabled by default.

| Variable  | Description                                              | Type    |
| --------- | -------------------------------------------------------- | ------- |
| bg_color  | background color of shlvl item                           | color   |
| color     | color of shlvl item                                      | color   |
| icon      | icon to display next to the shlvl number                 | string  |
| threshold | threshold of showing shlvl item. The default value is 1. | integer |

## status

| Variable         | Description                         | Type   |
| ---------------- | ----------------------------------- | ------ |
| bg_color         | background color when `$status` = 0 | color  |
| bg_color_failure | background color when `$status` > 0 | color  |
| color            | color when `$status` = 0            | string |
| color_failure    | color when `$status` > 0            | color  |
| icon             | icon when `$status` = 0             | string |
| icon_failure     | icon when `$status` > 0             | string |

## time

| Variable | Description                                 | Type   |
| -------- | ------------------------------------------- | ------ |
| bg_color | background color of time item               | color  |
| color    | color of time item                          | color  |
| format   | format of time item. Uses `date` formatting | string |

## vi_mode

| Variable         | Description                        | Type   |
| ---------------- | ---------------------------------- | ------ |
| default_bg_color | default bind mode background color | color  |
| default_color    | default bind mode color            | color  |
| default_icon     | default bind mode icon             | string |
| insert_bg_color  | insert bind mode background color  | color  |
| insert_color     | insert bind mode color             | color  |
| insert_icon      | insert bind mode icon              | string |
| replace_bg_color | replace bind mode background color | color  |
| replace_color    | replace bind mode color            | color  |
| replace_icon     | replace bind mode icon             | string |
| visual_bg_color  | visual bind mode background color  | color  |
| visual_color     | visual bind mode color             | color  |
| visual_icon      | visual bind mode icon              | string |

## virtual_env

| Variable | Description                                  | Type   |
| -------- | -------------------------------------------- | ------ |
| color    | color of virtual_env item                    | color  |
| icon     | icon to display in front of virtual_env item | string |

[`set_color`]: https://fishshell.com/docs/current/cmds/set_color.html
