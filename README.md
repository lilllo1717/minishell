
# Minishell

A minimal Unix shell written in C that mimics basic behaviors of Bash.


## Features

✅ Display an interactive prompt  
✅ Execute commands from `PATH` (e.g. `ls`, `cat`, `grep`)  
✅ Built-in commands:
- `echo` (with `-n`)
- `cd`
- `pwd`
- `export`
- `unset`
- `env`
- `exit`

✅ Input & output redirection:
- `<` input
- `>` output overwrite
- `>>` output append
- `<<` heredoc

✅ Pipes (`|`) between commands  
✅ Environment variable expansion (`$VAR`)  
✅ Return last exit status (`$?`)  
✅ Signal handling (`Ctrl + C`, `Ctrl + D`, `Ctrl + \`)  
✅ Proper memory management (no leaks)  



## 🚀 How to run

```bash
git clone https://github.com/lilllo1717/minishell.git
cd minishell
make
./minishell
```
## Example usage

```bash
minishell$ echo Hello World
Hello World

minishell$ ls | grep .c | wc -l
5

minishell$ export NAME=Lilo
minishell$ echo "Hello $NAME"
Hello Lilo

```
