The following sections contain tables of variable names, their descriptions, and their types, organized alphabetically.

| Type    | Description                                |
| ------- | ------------------------------------------ |
| boolean | string `true` or `false`                   |
| color   | argument that [`set_color`][] would accept |
| integer | number without decimals                    |
| list    | collection of other types                  |
| string  | sequence of characters                     |

Variables in these sections will be denoted as `foo_bar` but will actually be `tide_<INSERT HEADER>_foo_bar`. Variables that do not conform to this standard will be written out in full.

You can take a look at the default configurations in `~/.config/fish/functions/tide/configure/configs` for inspiration.

You can modify variables using `set --universal` from the command line or `set --global` in your `config.fish` file.

[`set_color`]: https://fishshell.com/docs/current/cmds/set_color.html
