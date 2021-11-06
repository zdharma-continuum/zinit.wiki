Please add your settings below!

# argocd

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

# kubectx

```zsh
zinit wait light-mode \
  from"gh-r" \
  bpick"kubectx;kubens" \
  sbin"kubectx;kubens" \
for ahmetb/kubectx
```