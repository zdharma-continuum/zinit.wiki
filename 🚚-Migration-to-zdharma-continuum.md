# Migrating from the zdharma repo to zdharma-continuum

When psprint deleted the original repository, `zinit` and some other
`zdharma` applications were broken. The reason behind that being that 
`zinit` is set to pull from the `zdharma` repo, which is now gone. 
Plugins hosted by the `zdharma` organization were broken in the same way. 

To get rid of the git errors and to restore the ability to receive updates from
this fork, follow these steps:

1. Change all references to `zdharma`, `Zsh-Packages` or `zinit-zsh` in your
dotfiles (such as .zshrc, .zprofile or any file sourced within) to
`zdharma-continuum`
([example](https://github.com/alichtman/dotfiles/commit/d70fa490d8b6bbeb85359501a6e835f5d579743b))

For the default added annexes, change them to
```shell
zinit light-mode for \                                                      
    zdharma-continuum/zinit-annex-readurl \                              
    zdharma-continuum/zinit-annex-bin-gem-node \                            
    zdharma-continuum/zinit-annex-patch-dl \                                
    zdharma-continuum/zinit-annex-rust
```

You can use the following command to automatically do make the changes for you. Be sure to double check the results and fix any issues before continuing.
```
find . -name '.git*' -type d -prune -name '.idea*' -type d -prune -o -type f -print0 | 
  xargs -0 sed -i \
    -e 's@(zdharma|Zsh-Packages|zinit-zsh)/@zdharma-continuum/@' \
    -e 's@/z-a-readurl@/zinit-annex-readurl@' \
    -e 's@/z-a-bin-gem-node@/zinit-annex-bin-gem-node@' \
    -e 's@/z-a-bin-rust@/zinit-annex-rust@' \
    -e 's@/z-a-patch-dl@/zinit-annex-patch-dl@'
```

2. In your zinit installation directory (by default `~/.zinit/bin`),
set the new repository as the git remote:

```shell
git remote set-url origin https://github.com/zdharma-continuum/zinit.git
git fetch origin
git branch -m master main
git branch -u origin/main main
git remote set-head origin -a
```

3. Kill all `zsh` / `tmux` sessions, start a new session (or re-source your
dotfiles), and run:

```shell
zinit delete --clean
```

so that the cached reference to `zdharma` repositories are removed, then

```shell
zinit update
```

Alternatively, if you're having issues with step 2 you can reinstall `zinit`
completely by deleting the `~/.zinit` folder (default) or whatever folder you
installed `zinit` in, and then following
[the installation instructions](..#Install) in this repo.

# Legacy issues

If you want to explore the issues on the original repo you do so at:

https://issueexplorer.com/repo/zdharma/zinit
