<!-- mdformat-toc start --slug=github --maxlevel=6 --minlevel=2 -->

- [Additional Recipes](#additional-recipes)
- [Setup](#setup)
  - [argo cd](#argo-cd)
  - [bat](#bat)
  - [checkmake](#checkmake)
  - [cmatrix](#cmatrix)
  - [delta](#delta)
  - [direnv](#direnv)
  - [Docker](#docker)
    - [buildx](#buildx)
    - [credential helpers](#credential-helpers)
  - [dust](#dust)
  - [exa](#exa)
  - [fd](#fd)
  - [fnm](#fnm)
  - [fogg](#fogg)
  - [fx](#fx)
  - [fzf](#fzf)
    - [fzf completion and key-bindings](#fzf-completion-and-key-bindings)
  - [gh](#gh)
  - [git-mkver](#git-mkver)
  - [git-sizer](#git-sizer)
  - [glow](#glow)
  - [golangci-lint](#golangci-lint)
  - [grex](#grex)
  - [homebrew](#homebrew)
  - [Hugo](#hugo)
  - [hyper](#hyper)
  - [hyperfine](#hyperfine)
  - [jq](#jq)
    - [Binary](#binary)
    - [Compile from source](#compile-from-source)
  - [kubectx](#kubectx)
  - [LazyGit](#lazygit)
  - [mdBook](#mdbook)
  - [neofetch](#neofetch)
  - [neovim](#neovim)
  - [procs](#procs)
  - [ripgrep](#ripgrep)
  - [shfmt](#shfmt)
  - [starship](#starship)
  - [stow](#stow)
  - [tmux](#tmux)
    - [tmux-mem-cpu-load](#tmux-mem-cpu-load)
    - [tmux + tmux-mem-cpu-load](#tmux--tmux-mem-cpu-load)
  - [tokei](#tokei)
  - [xplr](#xplr)

<!-- mdformat-toc end -->

## Additional Recipes<a name="additional-recipes"></a>

Find 120+ more recipes [here](https://github.com/zdharma-continuum/zinit/blob/main/tests/gh-r.zunit).

## Setup<a name="setup"></a>

Add the following snippet as the first plugin in your configuration:

```zsh
zinit light-mode for zdharma-continuum/zinit-annex-bin-gem-node
```

### [argo cd](https://github.com/argoproj/argo-cd)<a name="argo-cd"></a>

Argo CD is a declarative, GitOps continuous delivery tool for Kubernetes.

```zsh
zi for \
    as'completions' \
    atclone'
      ./argocd* completion zsh > _argocd' \
    atpull'%atclone' \
    from'gh-r' \
    if'[[ "$(uname -m)" == x86_64 ]]' \
    sbin'argocd* -> argocd' \
  argoproj/argo-cd
```

### [bat](https://github.com/sharkdp/bat)<a name="bat"></a>

A `cat(1)` clone with syntax highlighting and Git integration.

```zsh
zi for \
    from'gh-r' \
    lbin'!' \
    id-as \
    null \
  @sharkdp/bat
```

### [checkmake](https://github.com/mrtazz/checkmake)<a name="checkmake"></a>

An experimental tool for linting and checking Makefiles

```zsh
zi for \
    from'gh-r' \
    lbin'!checkmake* -> checkmake' \
    id-as \
    null \
  @mrtazz/checkmake
```

### [cmatrix](https://github.com/abishekvashok/cmatrix)<a name="cmatrix"></a>

Terminal based "The Matrix" like implementation

```zsh
zi for \
    as'program' \
    atclone"./configure --prefix=$ZPFX > /dev/null" \
    atpull'%atclone' \
    make"-j PREFIX=${ZPFX} install > /dev/null" \
    pick"cmatrix" \
  abishekvashok/cmatrix
```

### [delta](https://github.com/dandavison/delta)<a name="delta"></a>

A syntax-highlighting pager for git, diff, and grep output.

```zsh
zi for \
    from'gh-r' \
    sbin'**/delta -> delta' \
  dandavison/delta
```

### [direnv](https://github.com/direnv/direnv)<a name="direnv"></a>

Load and unload environment variables depending on the current directory.

```zsh
zi for \
    as"program" \
    atclone'./direnv hook zsh > zhook.zsh' \
    from"gh-r" \
    light-mode \
    mv"direnv* -> direnv" \
    src'zhook.zsh' \
  direnv/direnv
```

### Docker<a name="docker"></a>

#### [buildx](https://github.com/docker/buildx)<a name="buildx"></a>

Docker CLI plugin for extended build capabilities with BuildKit

```zsh
zi for \
    as'completions' \
    atclone'buildx* completion zsh > _buildx' \
    from"gh-r" \
    sbin'!buildx-* -> buildx' \
  @docker/buildx \
```

#### [credential helpers](https://github.com/docker/docker-credential-helpers)<a name="credential-helpers"></a>

Programs to keep Docker login credentials safe by storing them in platform keystores

```zsh
zi for \
    from"gh-r" \
    sbin'!* -> docker-credential-desktop' \
  @docker/docker-credential-helpers
```

### [dust](https://github.com/bootandy/dust)<a name="dust"></a>

A more intuitive version of du in rust

```zsh
zi for \
    from'gh-r' \
    lbin'!' \
    id-as \
    null \
  @bootandy/dust
```

### [exa](https://github.com/ogham/exa)<a name="exa"></a>

exa is a modern replacement for ls.

```zsh
zi for \
    atclone'cp -vf completions/exa.zsh _exa'  \
    from'gh-r' \
    sbin'**/exa -> exa' \
  ogham/exa
```

### [fd](https://github.com/sharkdp/fd)<a name="fd"></a>

A simple, fast, and user-friendly alternative to 'find'.

```zsh
zi for \
    from'gh-r' \
    lbin'!' \
    id-as \
    null \
  @sharkdp/fd
```

### [fnm](https://github.com/Schniz/fnm)<a name="fnm"></a>

Fast and simple Node.js version manager, built with Rust.

```zsh
zinit for \
    as'completion' \
    atclone"./fnm completions --shell zsh > _fnm.zsh" \
    atload'eval $(fnm env --shell zsh)' \
    atpull'%atclone' \
    blockf \
    from'gh-r' \
    nocompile \
    sbin'fnm' \
  @Schniz/fnm
```

### [fogg](https://github.com/chanzuckerberg/fogg)<a name="fogg"></a>

Fogg is an opinionated tool for managing infrastructure-as-code repositories
using Terraform.

```zsh
zi for \
    from'gh-r' \
    lbin'!' \
    id-as \
    null \
  @chanzuckerberg/fogg
```

### [fx](https://github.com/antonmedv/fx)<a name="fx"></a>

Command-line tool and terminal JSON viewer

```zsh
zi for \
    from'gh-r'  \
    sbin'**/fx* -> fx' \
  @antonmedv/fx
```

### fzf<a name="fzf"></a>

fzf is a general-purpose command-line fuzzy finder.

```zsh
zi for \
    from'gh-r'  \
    sbin'fzf'   \
  junegunn/fzf
```

#### fzf completion and key-bindings<a name="fzf-completion-and-key-bindings"></a>

```zsh
zi for \
    https://github.com/junegunn/fzf/raw/master/shell/{'completion','key-bindings'}.zsh
```

### [gh](https://github.com/cli/cli)<a name="gh"></a>

GitHub’s official command-line tool

```zsh
zi for \
    from'gh-r' \
    sbin'**/gh' \
  cli/cli
```

### [git-mkver](https://github.com/idc101/git-mkver)<a name="git-mkver"></a>

Automatic Semantic Versioning for git-based software development

```zsh
zi for \
    from'gh-r' \
    sbin'**/git-mkver' \
  idc101/git-mkver
```

### [git-sizer](https://github.com/github/git-sizer)<a name="git-sizer"></a>

Compute various size metrics for a Git repository, flagging those that might
cause problems.

```zsh
zi for \
    from'gh-r'      \
    sbin'git-sizer' \
  @github/git-sizer
```

### [glow](https://github.com/charmbracelet/glow)<a name="glow"></a>

Glow is a terminal-based markdown reader designed from the ground up to bring
out the beauty—and power—of the CLI.

```zsh
zi for \
    from'gh-r'  \
    sbin'**/glow' \
  charmbracelet/glow
```

### [golangci-lint](https://github.com/golangci/golangci-lint)<a name="golangci-lint"></a>

Fast linters Runner for Go

```zsh
zi for \
    atclone'golangci-lint completion zsh > _golangci-lint' \
    from'gh-r' \
    light-mode \
    nocompile \
    sbin \
  golangci/golangci-lint
```

### [grex](https://github.com/pemistahl/grex)<a name="grex"></a>

A command-line tool and library for generating regular expressions from
user-provided test cases.

```zsh
zi for \
    from'gh-r'  \
    sbin'g*x -> grex'  \
  pemistahl/grex
```

### [homebrew](https://brew.sh/)<a name="homebrew"></a>

The Missing Package Manager for macOS (or Linux).

```zsh
zi for \
    as'null' \
    atclone'%atpull' \
    atpull'
         ./bin/brew update --preinstall \
      && ln -sf $PWD/completions/zsh/_brew $ZINIT[COMPLETIONS_DIR] \
      && rm -f brew.zsh \
      && ./bin/brew shellenv --dummy-arg > brew.zsh \
      && zcompile brew.zsh' \
    depth'3' \
    nocompletions \
    sbin'bin/brew' \
    src'brew.zsh' \
  homebrew/brew
```

### Hugo<a name="hugo"></a>

```zsh
zi for \
    as"program" \
    from"gh-r" \
  @gohugoio/hugo
```

### [hyper](https://github.com/vercel/hyper)<a name="hyper"></a>

A terminal built on web technologies

```zsh
zi for \
    bpick'*.zip' \
    from'gh-r' \
    sbin'!**/bin/hyper' \
  @vercel/hyper
```

### [hyperfine](https://github.com/sharkdp/hyperfine)<a name="hyperfine"></a>

A command-line benchmarking tool.

```zsh
zi for \
    from'gh-r' \
    sbin'**/h*e -> hyperfine' \
  @sharkdp/hyperfine
```

### [jq](https://github.com/stedolan/jq)<a name="jq"></a>

jq is a lightweight and flexible command-line JSON processor.

#### Binary<a name="binary"></a>

```zsh
zi for \
    from'gh-r' \
    sbin'* -> jq' \
    nocompile \
  @jqlang/jq
```

#### Compile from source<a name="compile-from-source"></a>

```zsh
zinit for \
    configure'--with-oniguruma=builtin' \
    make \
  jqlang/jq
```

### [kubectx](https://github.com/ahmetb/kubectx)<a name="kubectx"></a>

```zsh
zi for \
    bpick'kubectx;kubens' \
    from'gh-r' \
    sbin'kubectx;kubens'  \
  ahmetb/kubectx
```

### [LazyGit](https://github.com/jesseduffield/lazygit)<a name="lazygit"></a>

A simple terminal UI for git commands

```zsh
zi for \
    from'gh-r' \
    sbin'**/lazygit' \
  jesseduffield/lazygit
```

### [mdBook](https://github.com/rust-lang/mdBook)<a name="mdbook"></a>

Create book from markdown files. Like Gitbook but implemented in Rust

```zsh
zi for \
  as'completions' \
  atclone'mdbook completions zsh > _mdbook' \
  sbin \
  @rust-lang/mdBook
```

### [neofetch](https://github.com/dylanaraps/neofetch)<a name="neofetch"></a>

A command-line system information tool

```zsh
zinit make for @dylanaraps/neofetch
```

### [neovim](https://github.com/neovim/neovim)<a name="neovim"></a>

Vim-fork focused on extensibility and usability

```zsh
zi for \
    from'gh-r' \
    sbin'**/nvim -> nvim' \
    ver'nightly' \
  neovim/neovim
```

### [procs](https://github.com/dalance/procs)<a name="procs"></a>

```zsh
zi for \
    from'gh-r' \
    sbin'**/procs -> procs' \
  dalance/procs
```

### [ripgrep](https://github.com/burntSushi/ripgrep)<a name="ripgrep"></a>

ripgrep recursively searches directories for a regex pattern while respecting
your gitignore

```zsh
zi for \
    from'gh-r' \
    sbin'**/rg -> rg' \
  BurntSushi/ripgrep
```

### [shfmt](https://github.com/mvdan/sh)<a name="shfmt"></a>

A shell parser, formatter, and interpreter.

```zsh
zi for \
    from'gh-r' \
    sbin'**/sh* -> shfmt' \
  @mvdan/sh
```

### [starship](https://github.com/starship/starship)<a name="starship"></a>

A minimal, blazing-fast, and infinitely customizable prompt for any shell!

```zsh
zi for \
    from'gh-r' \
    sbin'**/starship -> starship' \
  starship/starship
```

### [stow](https://github.com/aspiers/stow)<a name="stow"></a>

```zsh
zinit build for @aspiers/stow
```

### [tmux](https://github.com/tmux/tmux)<a name="tmux"></a>

A terminal multiplexer. It enables a number of terminals to be created,
accessed, and controlled from a single screen.

```zsh
zinit for \
    configure'--disable-utf8proc' \
    make \
  @tmux/tmux
```

#### [tmux-mem-cpu-load](https://github.com/thewtex/tmux-mem-cpu-load)<a name="tmux-mem-cpu-load"></a>

CPU, RAM, and load monitor for use with tmux

```zsh
zinit for \
    cmake \
  @thewtex/tmux-mem-cpu-load
```

#### tmux + tmux-mem-cpu-load<a name="tmux--tmux-mem-cpu-load"></a>

```zsh
zinit id-as for \
    cmake \
  @thewtex/tmux-mem-cpu-load \
    configure'--disable-utf8proc' make \
  @tmux/tmux
```

### [tokei](https://github.com/XAMPPRocky/tokei)<a name="tokei"></a>

A program that displays statistics about your code

```zsh
zi for \
    from'gh-r' \
    sbin'**/tokei -> tokei' \
  XAMPPRocky/tokei
```

### [xplr](https://github.com/sayanarijit/xplr)<a name="xplr"></a>

A hackable, minimal, fast TUI file explorer

```zsh
zi for \                                                                                                               <<<
    from'gh-r' \
    nocompile \
    sbin'**/xplr -> xplr' \
  sayanarijit/xplr
```

