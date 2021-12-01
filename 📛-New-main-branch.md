```zsh
zinit self-update
fatal: couldn't find remote ref master
Compiling Zinit (zcompile)…
Reloading Zinit for the current session…
```

We updated zinit's main branch from `master` to `main`. (See
https://github.com/zdharma-continuum/zinit/pull/100 for details)

`zinit self-update` will try to update the branch locally. If it fails
you can try the following:

```zsh
cd ${ZINIT[BIN_DIR]}
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
```

Still no luck?
- [open an issue](https://github.com/zdharma-continuum/zinit/issues/new?assignees=pschmitt&labels=%F0%9F%90%9E%20bug&title=%60master%60%20-%3E%20%60main%60%20migration&body=Ref%3A%0A-%20%23100)
