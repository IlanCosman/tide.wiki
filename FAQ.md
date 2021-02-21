These are some common issues that people have faced while using Tide.
Please read them and try their solutions before opening an issue similar to them.

## Tide prints errors every time I press enter

One common reason is that you are doing things meant only for interactive shells in your `config.fish`.

Tide spawns new shells in the background. These shells will load your `config.fish`,
which can cause problems if you have anything that's meant only for interactive shells in there.
Use `status is-interactive` to test for interactivity.

## I'm having font troubles

Font problems are almost never a bug in Tide. Make sure you have a nerd font installed and ***enabled*** in your terminal.
