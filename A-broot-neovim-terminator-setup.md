# Introduction

I document here the new setup I'm tuning in which I combine broot, neovim and terminator.

Both the setup and the document are WIP.

I'll use here as support the exemple of Rust but it works about the same in other environnements.

Some parts can be changed, see [variants](#variants).

Thanks to @w8grady for the `vim --servername` initial idea.

# Goals

* keep open broot and neovim side to side and use broot as tree viewer and opener for vim
* have a flexible setup: broot, neovim and terminator are basic tools that you should keep using as you do, this new combinations isn't a different world
* Keep neovim uncluttered, don't prevent the shortcuts you already use for navigation and opening

# Predating uses of broot + neovim

I expect to keep those two habits:
* start `br`, navigate to a file, then do `:e` which opens it in neovim, replacing broot, then do my coding session in there
* start `br`, navigate to a file, hit `<enter>` which opens it in a new terminal (a new window) for short edition, hit `:x` in neovim which closes the terminal and brings me back to broot.

# Common terminals layout

![terminals layout](https://miaou.dystroy.org/file-host/13c21f5f80b7eac86931e17f.png)
[full size image](https://miaou.dystroy.org/file-host/13c21f5f80b7eac86931e17f.png)

The most important and common terminals here are:
* the navigation terminal, left, open on broot
* neovim, middle
* a compilation / test terminal on right. Here it does a check of the code on save of the code 

# Preparation / configuration

## broot

In broot conf.toml file:

```
[[verbs]]
key = "ctrl-e"
execution = "nvr --remote {file}"
leave_broot = false
```
You can define another triggering key.

## neovim

Install [neovim-remote](https://github.com/mhinz/neovim-remote).

In ~/.bash_aliases:

```
alias ee="NVIM_LISTEN_ADDRESS=/tmp/nvimsocket nvim"
```

(adapt for your prefered shell)

## rust check on save

In ~/.bash_aliases

```
alias cck="cargo watch -s 'cargo check --color always 2>&1 | head -n $(($(tput lines) - 5))'"
```

This uses [cargo-watch](https://github.com/passcod/cargo-watch) to run a `cargo check` when a file changes and show the head of the result (so that you don't have to go to that terminal to read). I use similar shorcuts for other languages like Go or Javascript linting.

# Example Launch

In terminator do `ctrl-shift-t` to open a new tab, then type `c bro` then `<enter>` (thanks to scm-breeze).

Launch broot with `br` or `br src`.

`ctrl-shift-e` to open a terminal right of broot.

`ee` + `<enter>` to launch neovim as server.

`ctrl-shift-e` to open another terminal to the right.

`cck` + `<enter>` to launch the check on save.

(I rarely launch the third one immediately, only when needed)

# Limits

* selection done inside vim doesn't change the broot panel (which may be a good thing)
* going to the broot panel is done with the terminator shorcut (alt-leftarrow), which is OK
* going to the vim panel is manually done (alt-rightarrow), which is regrettable

# TODO

* make it easy to have several parallel sessions

# Variants

## vim instead of neovim

This should be even easier than with neovim as vim has the `--servername` parameter

## tmux or screen instead of terminator

I prefer terminator on the desktop because of its real terminals, scrollbars, copy-pasting, sane shortcuts, etc. but screen and tmux have a more advanced session system which might be convenient for easier opening of the setup.