# Programs & Plugin configurations

## Setup

Most if not all of the programs require the `zinit-annex-bin-gem-node`.

Add the following snippet as the first plugin in your configuration:

```zsh
zinit light-mode for zdharma-continuum/zinit-annex-bin-gem-node
```

The following snippet sets a variable to determine the correct binary to download. It isn't required, but
as of 01/01/2022, `zinit` binary selection will choose the wrong binary for some projects. I'm
working on a PR to address this.

```zsh
case "$OSTYPE" in
  linux*) bpick='*((#s)|/)*(linux|musl)*((#e)|/)*' ;;
  darwin*) bpick='*(macos|darwin)*' ;;
  *) echo 'WARN: unsupported system -- some cli programs might not work' ;;
esac
```

## Programs & Plugins list

### [argo-cd](https://github.com/argoproj/argo-cd)

A Powerful declarative continuous delivery pipeline with a fully-loaded UI.

```zsh
zinit for \
    as'completions' \
    atclone'
      ./argocd* completion zsh > _argocd' \
    atpull'%atclone' \
    from'gh-r' \
    if'[[ "$(uname -m)" == x86_64 ]]' \
    light-mode \
    sbin'argocd* -> argocd' \
    wait \
  argoproj/argo-cd
```

### [bat](https://github.com/sharkdp/bat)

A cat(1) clone with syntax highlighting and Git integration.

```zsh
zinit for \
    from'gh-r' \
    sbin'**/bat -> bat' \
  @sharkdp/bat \
```

### [delta](https://github.com/dandavison/delta)

A syntax-highlighting pager for git, diff, and grep output

```zsh
zinit for \
    from'gh-r' \
    sbin'**/delta -> delta' \
  dandavison/delta
```

### [exa](https://github.com/ogham/exa)

A modern replacement for ‘ls’.

```zsh
zinit for \
    from'gh-r' \
    sbin'**/exa -> exa'
    atclone'cp -vf completions/exa.zsh _exa'  \
  ogham/exa
```

### [fd](https://github.com/sharkdp/fd)

A simple, fast, and user-friendly alternative to 'find'.

```zsh
zinit for \
    as'command' \
    from'gh-r' \
    sbin'**/fd -> fd' \
  @sharkdp/fd
```

### fzf-bin

```zsh
zinit for \
    atclone'mkdir -p $ZPFX/{bin,man/man1}' \
    atpull'%atclone' \
    from'gh-r' \
    dl'
      https://raw.githubusercontent.com/junegunn/fzf/master/shell/completion.zsh -> _fzf_completion;
      https://raw.githubusercontent.com/junegunn/fzf/master/shell/key-bindings.zsh -> key-bindings.zsh;
      https://raw.githubusercontent.com/junegunn/fzf/master/man/man1/fzf-tmux.1 -> $ZPFX/man/man1/fzf-tmux.1;
      https://raw.githubusercontent.com/junegunn/fzf/master/man/man1/fzf.1 -> $ZPFX/man/man1/fzf.1' \
    id-as'junegunn/fzf' \
    nocompile \
    pick'/dev/null' \
    sbin'fzf' \
    src'key-bindings.zsh' \
  @junegunn/fzf
```

### [git-sizer](https://github.com/github/git-sizer)

Compute various size metrics for a Git repository, flagging those that might
cause problems.

```zsh
zinit for \
    as'command'     \
    bpick"${bpick}" \
    from'gh-r'      \
    sbin'git-sizer' \
  @github/git-sizer
```

### [glow](https://github.com/charmbracelet/glow)

Glow is a terminal-based markdown reader designed from the ground up to bring
out the beauty—and power—of the CLI.

```zsh
zinit for \
    as'command' \
    from'gh-r'  \
    sbin'glow'  \
  charmbracelet/glow
```

### [grex](https://github.com/pemistahl/grex)

A command-line tool and library for generating regular expressions from
user-provided test cases.

```zsh
zinit for \
    as'command' \
    from'gh-r'  \
    sbin'grex'  \
  pemistahl/grex
```

### [homebrew](https://brew.sh/)

```zsh
zinit for \
    as'null' \
    atclone'%atpull' \
    atpull'
      ./bin/brew update --preinstall \
      && ln -sf $PWD/completions/zsh/_brew $ZINIT[COMPLETIONS_DIR] \
      && rm -f brew.zsh \
      && ./bin/brew shellenv --dummy-arg > brew.zsh \
      && zcompile brew.zsh' \
    depth'3' \
    nocompletions  \
    sbin'bin/brew' \
    src'brew.zsh'  \
    wait \
  Homebrew/brew
```

### [hyperfine](https://github.com/sharkdp/hyperfine)

```zsh
zinit for \
    from'gh-r'  \
    sbin'**/hyperfine -> hyperfine' \
  @sharkdp/hyperfine
```

### [jq](https://github.com/stedolan/jq)

```zsh
zinit for \
    atclone'
      autoreconf -fi \
      && ./configure --with-oniguruma=builtin \
      && make \
      && ln -sfv $PWD/jq.1 $ZPFX/man/man1' \
    as'null' \
    if'(( ! ${+commands[jq]} ))' \
    lucid    \
    sbin'jq' \
    wait     \
  stedolan/jq
```

### [kubectx](https://github.com/ahmetb/kubectx)

```zsh
zinit for \
    bpick'kubectx;kubens' \
    from'gh-r' \
    light-mode \
    sbin'kubectx;kubens'  \
    wait \
  ahmetb/kubectx
```

### [neovim](https://github.com/neovim/neovim)

```zsh
zinit for \
    bpick"${bpick}" \
    from'gh-r'      \
    sbin'**/bin/nvim -> nvim' \
  neovim/neovim
```

### [ripgrep](https://github.com/burntSushi/ripgrep)

```zsh
zinit for \
    from'gh-r'  \
    sbin'**/rg -> rg' \
  burntSushi/ripgrep
```

### [shfmt](https://github.com/mvdan/sh)

```zsh
zinit for \
    bpick"${bpick}" \
    from'gh-r'      \
    sbin'shfmt* -> shfmt' \
  @mvdan/sh
```