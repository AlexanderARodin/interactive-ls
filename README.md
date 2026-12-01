# interactive-ls (ils)
interactive wrapper over `ls` to view the file system inspired by ViFM

# requirements
- POSIX shell
- `readlink` command

# tricks for auto-cd into last directory
add into `~/.bashrc`
```bashrc
aliase ils='cd "$(/path/to/ils -p)"'
```

# option
- `-p`: print last dir into stdout (usually for `cd`)

# keys
- q: exit
- j/k: move
- h/l: out/in directory
- J/K: half-page
- g/G: home/end
- i/e: edint/view via vim/less
