Please add your settings below!

# [🦑 Argo CD](https://github.com/argoproj/argo-cd)

```zsh
zinit wait light-mode \
  if'[[ "$(uname -m)" == x86_64 ]]' \
  as"completions" \
  from"gh-r" \
  sbin"argocd* -> argocd" \
  atclone"./argocd* completion zsh > _argocd" \
  atpull"%atclone" \
for argoproj/argo-cd
```

# [🍺 brew](https://brew.sh/)

```zsh
zinit wait \
  as"null" \
  depth"3" \
  sbin"bin/brew" \
  atclone'./bin/brew update --preinstall &&
          ln -sf $PWD/completions/zsh/_brew $ZINIT[COMPLETIONS_DIR] &&
          rm -f brew.zsh &&
          ./bin/brew shellenv --dummy-arg > brew.zsh &&
          zcompile brew.zsh' \
  atclone"%atpull" \
  src'brew.zsh' \
  nocompletions \
  for Homebrew/brew
```

# [jq](https://github.com/stedolan/jq)

```zsh
zinit if'(( ! ${+commands[jq]} ))' \
  wait lucid as"null" \
  atclone'autoreconf -fi &&
          ./configure --with-oniguruma=builtin &&
          make &&
          ln -sfv $PWD/jq.1 $ZPFX/man/man1' \
  sbin"jq" \
  for stedolan/jq
```

# [kubectx](https://github.com/ahmetb/kubectx)

```zsh
zinit wait light-mode \
  from"gh-r" \
  bpick"kubectx;kubens" \
  sbin"kubectx;kubens" \
for ahmetb/kubectx
```
