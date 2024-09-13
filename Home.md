This project implemented a simple Sudoku game with Command Line Interface.

# Usage

Type `help` in CLI to check out all available commands.

```
(Cli) help
```

For help of one specific command, you could run:

```shell
command_name -h
// or
help command_name
```

To enable verbose output, use `-v` or `—-verbose`:

```
help -v
// or using predefined alias
hh  // alias of help -v
```

> [!important]
> `help` command is very useful! 
> All commands, its parameters, parameter type and range are all described in the help text.

# Pre-defined Alias

Pre-defined alias are created at program startup using auto-script stored in `.sudokurc`

> You could edit `.sudokurc` file to add your own command script to run when program starting up.

With pre-defined alias, you could run command with its short alias:

```shell
show -c
// using alias
sh -c
```

```shell
newgame -d 0.3
// using alias
n -d 0.3
```

# Used Packages

- `sudokutools` Used to provide basic algorithms and operations about Sudoku
- `cmd2` Used to create simple CLI in Python

You could search those packages by name on PyPI.