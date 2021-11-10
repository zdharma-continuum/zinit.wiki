# Migrating from the zdharma repo to this mirror

Since `@psprint` deleted the original repo, `zinit` and maybe some other 
`zdharma` applications are currently broken. The reason is that `zinit` is
trying to pull from the `zdharma` repo, which is gone. Plugins made by `zdharma` 
are broken in the same way. To get rid of the git errors and to restore the 
ability to receive updates to this fork when those are available, 
follow these steps:

1. Change all references to `zdharma`, `Zsh-Packages` or `zinit-zsh` in your 
dotfiles (such as .zshrc, .zprofile or any file sourced within) to 
`zdharma-continuum` 
([example](https://github.com/alichtman/dotfiles/commit/d70fa490d8b6bbeb85359501a6e835f5d579743b))

2. In your zinit installation directory (by default ~/.zinit/bin), 
set the new repository as the git remote: 

```shell
git remote set-url origin https://github.com/zdharma-continuum/zinit.git
git pull
```

3. Kill all `zsh` / `tmux` sessions, start a new session (or re-source your 
dotfiles), and run:

```shell
zinit update
```

Alternatively, if you're having issues with step 2 you can reinstall `zinit` 
completely by deleting the `~/.zinit` folder (default) or whatever folder you 
installed `zinit` in, and then following 
[the installation instructions](..#Install) in this repo.
