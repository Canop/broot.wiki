# Introduction

This document describes using broot as a global `ls` replacement and file navigator. This is a beta feature.

This contribution page is authored and maintained by @asdf8dfafjk

# Motivation

Often the first thing one does after entering a directory in a terminal is running `ls` (and sometimes running `ls` <child-item>) to familiarize oneself with the directory. And of course, there are accompanying operations on files/directories. Broot can almost entirely remove the need for a manual issuance of `ls` command, and also makes param completion much, much faster.

# Setup 

## Broot 

This setup works best with either multiple monitors or some other way to have a window always visible. 

* Build broot with the 'client-server' feature. `cargo build --release --features "client-server"`
* Open a broot instance with the `listen` argument, thus-  `broot --listen GLOBAL_FM`. 
* Move this broot instance to either a secondary monitor or somewhere it is always visible (some window managers allow a pinned window in all workspaces).


## Shell


### ls replacement

In your shell of choice, add a hook for cd. 

Hooks for some popular shells:

#### zsh

```
chpwd(){ ( broot --send GLOBAL_FM "$PWD" & ) > /dev/null 2>&1 }
```

#### Powershell

```
Remove-Alias cd
function cd()
{
	Set-Location @args
	broot --send GLOBAL_FM (Get-Location)
}
```

From here on, all `cd` invocations (in a new shell) would update the global broot instance for an instant overview.

### Quick file/directory completion

The workflow would go like this- in the global instance, navigate to the file or directory you'd like to act on in your shell. Switch back to the shell window and hit a shortcut to enter the file/directory in terminal. There is often another use case where broot is currently in the last navigated directory and a new terminal can then be opened and the navigation to that directory can be quick. This relies on `broot`'s `--get-root` sub-feature of client-server feature. 

#### zsh 

Add these lines to your `zshrc`: 

```
get_broot_selection()
{
	BROOT_SELECTION=$(broot --send global --get-root)
	BUFFER="$BUFFER $BROOT_SELECTION"
}

zle -N get_broot_selection

bindkey "^[^M" get_broot_selection
```

Next hit alt-enter in terminal to see the current broot selection in terminal. 

Note there is also a clipboard feature, behind compilation feature flag that allows you to use hit alt-c to copy full path from broot. The `get-root` feature is more flexible in certain situations, while also not requiring an explicit copy. 

# Demo

[Demo Video](https://vimeo.com/470600748)

# Current limitations 

Broot doesn't update live. Careful if you expect a file to be created and you don't see it in broot. A workaround is to invoke a `cd .`.

# References

[Documentation](https://github.com/Canop/broot/blob/master/client-server.md)

