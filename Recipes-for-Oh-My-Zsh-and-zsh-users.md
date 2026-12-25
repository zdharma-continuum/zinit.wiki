# Recipes for Oh My Zsh and zsh-users

This page gives a zinit recipe for each Oh My Zsh plugin, each Oh My Zsh theme, and each zsh-users plugin.
A script made the recipes and tested each one. Put a recipe in `.zshrc` after the line that sources `zinit.zsh`.

## Results

| Set | Items | Result |
| --- | --- | --- |
| Oh My Zsh plugins | 381 | 363 pass, 18 skip |
| Oh My Zsh themes | 143 | 142 pass, 1 skip |
| zsh-users plugins | 6 | 6 pass |

Oh My Zsh was at commit 85eb471f60886ff4344dc7ede65b247640ccb287 (2026-12-22). The test ran on macOS with zsh 5.9.3.

## How the test works

The script runs each recipe two times in `zsh -f -i` on a pseudo-terminal. `HOME` and `ZINIT[HOME_DIR]` point to an empty directory.
The first run installs the recipe. The second run loads it from disk, and only the second run counts.

- `pass`: the second run printed nothing and returned 0. Each function that the recipe marked for autoload was found on `fpath`.
- `skip`: the plugin stopped because a tool is not installed on the test machine. The note names the tool.
- `fail`: any other result. The note shows the first line of output.

A theme must also set `PROMPT`, and the expanded prompt must not contain a literal `$(`. The test expands the prompt in a Git repository.

A `pass` with the note "not installed here" means the plugin loaded, but it refers to a command that the test machine does not have.
The test did not run the code that depends on that command.

## Recipe patterns

A plugin with one file is a plain snippet.

```zsh
zinit snippet OMZP::git
```

A plugin with more files needs the `svn` ice, which downloads the whole directory. zinit does this with Git, so you do not need Subversion.

```zsh
zinit ice svn
zinit snippet OMZP::aws
```

A plugin that has only a completion file needs the `as"completion"` ice.

```zsh
zinit ice as"completion"
zinit snippet OMZP::celery/_celery
```

A plugin that autoloads a function from its own directory needs that directory on `fpath`.

```zsh
zinit ice svn atinit'fpath+=( $ZINIT[SNIPPETS_DIR]/OMZP::scd )'
zinit snippet OMZP::scd
```

Some plugins call functions from the Oh My Zsh `lib` directory. Their recipes load the needed `OMZL::` files first.

Each theme needs these lines before its own recipe. `theme-and-appearance.zsh` sets the `promptsubst` option.

```zsh
zinit snippet OMZL::async_prompt.zsh
zinit snippet OMZL::git.zsh
zinit snippet OMZL::prompt_info_functions.zsh
zinit snippet OMZL::spectrum.zsh
zinit snippet OMZL::theme-and-appearance.zsh
```

Run `compinit` after the recipes, then `zinit cdreplay -q`, as the test does.


## Oh My Zsh plugins

381 plugins: 363 pass, 18 skip.

| Name | Recipe | Result | Note |
| --- | --- | --- | --- |
| 1password | `zinit snippet OMZL::clipboard.zsh`<br>`zinit ice svn atinit'fpath+=( $ZINIT[SNIPPETS_DIR]/OMZP::1password )'`<br>`zinit snippet OMZP::1password` | skip | needs `op`, which is not installed here. The plugin returns 1 at its guard |
| alias-finder | `zinit ice svn`<br>`zinit snippet OMZP::alias-finder` | pass |  |
| aliases | `zinit ice svn`<br>`zinit snippet OMZP::aliases` | pass |  |
| ansible | `zinit snippet OMZP::ansible` | pass |  |
| ant | `zinit ice svn`<br>`zinit snippet OMZP::ant` | pass |  |
| apache2-macports | `zinit snippet OMZP::apache2-macports` | pass |  |
| appsignal-cli | `zinit ice svn`<br>`zinit snippet OMZP::appsignal-cli` | pass | not installed here: `appsignal-cli` |
| arcanist | `zinit snippet OMZP::arcanist` | pass |  |
| archlinux | `zinit snippet OMZP::archlinux` | pass | not installed here: `aura`, `pacaur`, `paru`, `trizen`, `xdg-open`, `yay` |
| arduino-cli | `zinit snippet OMZP::arduino-cli` | pass | not installed here: `arduino-cli` |
| argocd | `zinit snippet OMZP::argocd` | pass | not installed here: `argocd` |
| asdf | `zinit snippet OMZP::asdf` | pass | not installed here: `asdf` |
| autoenv | `zinit snippet OMZP::autoenv` | skip | needs `autoenv`, which is not installed here |
| autojump | `zinit snippet OMZP::autojump` | skip | needs `autojump`, which is not installed here |
| autopep8 | `zinit ice as"completion"`<br>`zinit snippet OMZP::autopep8/_autopep8` | pass |  |
| aws | `zinit snippet OMZP::aws` | pass | not installed here: `aws`, `aws_completer`, `aws_zsh_completer.sh` |
| azure | `zinit snippet OMZP::azure` | pass | not installed here: `az_zsh_completer.sh` |
| battery | `zinit snippet OMZP::battery` | pass | not installed here: `acpi`, `acpitool`, `termux-battery-status` |
| bazel | `zinit ice svn`<br>`zinit snippet OMZP::bazel` | pass |  |
| bbedit | `zinit snippet OMZP::bbedit` | pass |  |
| bedtools | `zinit ice as"completion"`<br>`zinit snippet OMZP::bedtools/_bedtools` | pass |  |
| bgnotify | `zinit snippet OMZP::bgnotify` | pass | not installed here: `growlnotify`, `kdialog`, `notifu`, `notify-send`, `swaymsg`, `terminal-notifier`, `xprop` |
| bitwarden | `zinit snippet OMZP::bitwarden` | pass |  |
| bower | `zinit ice svn`<br>`zinit snippet OMZP::bower` | pass |  |
| branch | `zinit snippet OMZP::branch` | pass |  |
| brew | `zinit snippet OMZP::brew` | pass |  |
| bridgetown | `zinit snippet OMZP::bridgetown` | pass |  |
| buf | `zinit snippet OMZP::buf` | pass | not installed here: `buf` |
| bun | `zinit snippet OMZP::bun` | pass | not installed here: `bun` |
| bundler | `zinit ice svn`<br>`zinit snippet OMZP::bundler` | pass |  |
| cabal | `zinit snippet OMZP::cabal` | pass | loads in full. Exit 1 is the status of its last line, a test for `cab` |
| cake | `zinit snippet OMZP::cake` | pass |  |
| cakephp3 | `zinit snippet OMZP::cakephp3` | pass |  |
| capistrano | `zinit ice svn`<br>`zinit snippet OMZP::capistrano` | pass |  |
| cask | `zinit snippet OMZP::cask` | skip | needs `cask`, which is not installed here |
| catimg | `zinit ice svn`<br>`zinit snippet OMZP::catimg` | pass |  |
| cdk | `zinit ice svn`<br>`zinit snippet OMZP::cdk` | pass |  |
| celery | `zinit ice as"completion"`<br>`zinit snippet OMZP::celery/_celery` | pass |  |
| charm | `zinit snippet OMZP::charm` | pass | not installed here: `charm` |
| chezmoi | `zinit snippet OMZP::chezmoi` | pass | not installed here: `chezmoi` |
| chruby | `zinit snippet OMZP::chruby` | pass |  |
| chucknorris | `zinit ice svn`<br>`zinit snippet OMZP::chucknorris` | skip | needs `strfile` (fortune), which is not installed here |
| cloudfoundry | `zinit snippet OMZP::cloudfoundry` | pass |  |
| codeclimate | `zinit ice as"completion"`<br>`zinit snippet OMZP::codeclimate/_codeclimate` | pass |  |
| codex | `zinit snippet OMZP::codex` | pass |  |
| coffee | `zinit snippet OMZL::clipboard.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::coffee` | pass |  |
| colemak | `zinit ice svn`<br>`zinit snippet OMZP::colemak` | pass |  |
| colored-man-pages | `zinit ice svn`<br>`zinit snippet OMZP::colored-man-pages` | pass |  |
| colorize | `zinit snippet OMZP::colorize` | pass | not installed here: `chroma`, `pygmentize` |
| command-not-found | `zinit snippet OMZP::command-not-found` | pass |  |
| common-aliases | `zinit snippet OMZL::functions.zsh`<br>`zinit snippet OMZP::common-aliases` | pass | not installed here: `duf` |
| compleat | `zinit snippet OMZP::compleat` | pass | not installed here: `compleat` |
| composer | `zinit snippet OMZP::composer` | pass | not installed here: `composer` |
| conda | `zinit snippet OMZP::conda` | pass |  |
| conda-env | `zinit snippet OMZP::conda-env` | pass |  |
| copybuffer | `zinit snippet OMZL::clipboard.zsh`<br>`zinit snippet OMZP::copybuffer` | pass |  |
| copyfile | `zinit snippet OMZP::copyfile` | pass |  |
| copypath | `zinit snippet OMZL::clipboard.zsh`<br>`zinit snippet OMZP::copypath` | pass |  |
| cp | `zinit snippet OMZP::cp` | pass |  |
| cpanm | `zinit ice as"completion"`<br>`zinit snippet OMZP::cpanm/_cpanm` | pass |  |
| dash | `zinit snippet OMZL::functions.zsh`<br>`zinit snippet OMZP::dash` | pass |  |
| dbt | `zinit snippet OMZP::dbt` | pass |  |
| debian | `zinit snippet OMZP::debian` | pass | not installed here: `apt`, `aptitude` |
| deno | `zinit snippet OMZP::deno` | pass |  |
| dircycle | `zinit snippet OMZP::dircycle` | pass |  |
| direnv | `zinit snippet OMZP::direnv` | skip | needs `direnv`, which is not installed here |
| dirhistory | `zinit snippet OMZP::dirhistory` | pass |  |
| dirpersist | `zinit snippet OMZP::dirpersist` | pass |  |
| dnf | `zinit ice svn`<br>`zinit snippet OMZP::dnf` | pass | not installed here: `dnf5` |
| dnote | `zinit ice as"completion"`<br>`zinit snippet OMZP::dnote/_dnote` | pass |  |
| docker | `zinit ice svn`<br>`zinit snippet OMZP::docker` | pass |  |
| docker-compose | `zinit ice svn`<br>`zinit snippet OMZP::docker-compose` | pass |  |
| doctl | `zinit snippet OMZP::doctl` | pass | not installed here: `doctl` |
| dotenv | `zinit ice svn`<br>`zinit snippet OMZP::dotenv` | pass |  |
| dotnet | `zinit snippet OMZP::dotnet` | pass |  |
| droplr | `zinit snippet OMZP::droplr` | pass |  |
| drush | `zinit snippet OMZL::functions.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::drush` | pass | loads in full. Exit 1 is the status of its last line, with `drush` not installed here |
| eecms | `zinit snippet OMZP::eecms` | pass |  |
| emacs | `zinit ice svn`<br>`zinit snippet OMZP::emacs` | pass |  |
| ember-cli | `zinit ice svn`<br>`zinit snippet OMZP::ember-cli` | pass |  |
| emoji | `zinit ice svn`<br>`zinit snippet OMZP::emoji` | pass |  |
| emoji-clock | `zinit snippet OMZP::emoji-clock` | pass |  |
| emotty | `zinit ice svn`<br>`zinit snippet OMZP::emotty` | pass |  |
| encode64 | `zinit snippet OMZP::encode64` | pass |  |
| extract | `zinit ice svn`<br>`zinit snippet OMZP::extract` | pass | not installed here: `7z`, `7za`, `7zz`, `lrunzip`, `lrzuntar`, `lzip`, `pbzip2`, `pigz`, `pixz`, `unar`, `unrar` |
| eza | `zinit snippet OMZP::eza` | pass |  |
| fabric | `zinit ice svn`<br>`zinit snippet OMZP::fabric` | pass |  |
| fancy-ctrl-z | `zinit snippet OMZP::fancy-ctrl-z` | pass |  |
| fasd | `zinit snippet OMZP::fasd` | pass | not installed here: `fasd` |
| fastfile | `zinit snippet OMZP::fastfile` | pass |  |
| fbterm | `zinit snippet OMZP::fbterm` | pass | not installed here: `fbterm` |
| firewalld | `zinit snippet OMZP::firewalld` | pass |  |
| fizzy | `zinit snippet OMZP::fizzy` | pass | not installed here: `fizzy` |
| flutter | `zinit snippet OMZP::flutter` | pass | not installed here: `flutter` |
| fluxcd | `zinit snippet OMZP::fluxcd` | pass | not installed here: `flux` |
| fnm | `zinit snippet OMZP::fnm` | pass | not installed here: `fnm` |
| fnox | `zinit snippet OMZP::fnox` | pass | not installed here: `fnox` |
| foot | `zinit snippet OMZP::foot` | pass |  |
| forklift | `zinit snippet OMZP::forklift` | pass |  |
| fossil | `zinit ice svn`<br>`zinit snippet OMZP::fossil` | pass |  |
| frontend-search | `zinit snippet OMZL::functions.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::frontend-search` | pass |  |
| fzf | `zinit snippet OMZP::fzf` | pass | not installed here: `ag`, `apt`, `apt-get`, `fzf-share` |
| gas | `zinit ice as"completion"`<br>`zinit snippet OMZP::gas/_gas` | pass |  |
| gatsby | `zinit ice as"completion"`<br>`zinit snippet OMZP::gatsby/_gatsby` | pass |  |
| gcloud | `zinit snippet OMZP::gcloud` | pass |  |
| gcx | `zinit snippet OMZP::gcx` | pass | not installed here: `gcx` |
| geeknote | `zinit ice svn`<br>`zinit snippet OMZP::geeknote` | pass |  |
| gem | `zinit ice svn`<br>`zinit snippet OMZP::gem` | pass |  |
| genpass | `zinit ice svn atinit'fpath+=( $ZINIT[SNIPPETS_DIR]/OMZP::genpass )'`<br>`zinit snippet OMZP::genpass` | pass |  |
| gh | `zinit snippet OMZP::gh` | pass |  |
| git | `zinit snippet OMZL::async_prompt.zsh`<br>`zinit snippet OMZL::clipboard.zsh`<br>`zinit snippet OMZL::git.zsh`<br>`zinit snippet OMZP::git` | pass |  |
| git-auto-fetch | `zinit snippet OMZP::git-auto-fetch` | pass |  |
| git-commit | `zinit ice svn`<br>`zinit snippet OMZP::git-commit` | pass |  |
| git-escape-magic | `zinit ice svn atinit'fpath+=( $ZINIT[SNIPPETS_DIR]/OMZP::git-escape-magic )'`<br>`zinit snippet OMZP::git-escape-magic` | pass |  |
| git-extras | `zinit snippet OMZP::git-extras` | pass |  |
| git-flow | `zinit snippet OMZL::async_prompt.zsh`<br>`zinit snippet OMZL::git.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::git-flow` | pass | loads in full. Exit 1 is the status of its last line, with `git-flow` not installed here |
| git-flow-avh | `zinit snippet OMZP::git-flow-avh` | pass |  |
| git-hubflow | `zinit snippet OMZP::git-hubflow` | pass |  |
| git-lfs | `zinit snippet OMZL::async_prompt.zsh`<br>`zinit snippet OMZL::git.zsh`<br>`zinit snippet OMZP::git-lfs` | pass |  |
| git-prompt | `zinit ice svn`<br>`zinit snippet OMZP::git-prompt` | pass |  |
| gitfast | `zinit snippet OMZL::async_prompt.zsh`<br>`zinit snippet OMZL::git.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::gitfast` | pass |  |
| github | `zinit ice svn`<br>`zinit snippet OMZP::github` | pass | loads. Prints the upstream deprecation warning. Use `OMZP::gh` |
| gitignore | `zinit snippet OMZP::gitignore` | pass |  |
| glab | `zinit snippet OMZP::glab` | pass | not installed here: `glab` |
| glassfish | `zinit ice svn`<br>`zinit snippet OMZP::glassfish` | pass |  |
| globalias | `zinit snippet OMZP::globalias` | pass |  |
| gnu-utils | `zinit snippet OMZP::gnu-utils` | pass |  |
| golang | `zinit ice svn`<br>`zinit snippet OMZP::golang` | pass |  |
| gpg-agent | `zinit snippet OMZP::gpg-agent` | pass |  |
| gradle | `zinit ice svn`<br>`zinit snippet OMZP::gradle` | pass |  |
| grails | `zinit snippet OMZP::grails` | pass |  |
| grc | `zinit snippet OMZP::grc` | pass |  |
| grunt | `zinit snippet OMZP::grunt` | pass |  |
| gulp | `zinit snippet OMZP::gulp` | pass |  |
| hanami | `zinit snippet OMZP::hanami` | pass |  |
| hasura | `zinit snippet OMZP::hasura` | pass | not installed here: `hasura` |
| hcloud | `zinit snippet OMZP::hcloud` | pass | not installed here: `hcloud` |
| helm | `zinit snippet OMZP::helm` | pass |  |
| herdr | `zinit snippet OMZP::herdr` | pass | not installed here: `herdr` |
| hermes | `zinit snippet OMZP::hermes` | pass | not installed here: `hermes` |
| heroku | `zinit snippet OMZP::heroku` | pass |  |
| heroku-alias | `zinit snippet OMZP::heroku-alias` | pass |  |
| history | `zinit snippet OMZP::history` | pass |  |
| history-substring-search | `zinit ice svn`<br>`zinit snippet OMZP::history-substring-search` | pass |  |
| hitchhiker | `zinit ice svn`<br>`zinit snippet OMZP::hitchhiker` | skip | needs `strfile` (fortune), which is not installed here |
| hitokoto | `zinit snippet OMZP::hitokoto` | pass |  |
| homestead | `zinit snippet OMZP::homestead` | pass |  |
| httpie | `zinit ice as"completion"`<br>`zinit snippet OMZP::httpie/_httpie` | pass |  |
| invoke | `zinit snippet OMZP::invoke` | pass | not installed here: `invoke` |
| ionic | `zinit snippet OMZP::ionic` | pass |  |
| ipfs | `zinit ice as"completion"`<br>`zinit snippet OMZP::ipfs/_ipfs` | pass |  |
| isodate | `zinit snippet OMZP::isodate` | pass |  |
| istioctl | `zinit snippet OMZP::istioctl` | pass | not installed here: `istioctl` |
| iterm2 | `zinit ice svn`<br>`zinit snippet OMZP::iterm2` | pass |  |
| jake-node | `zinit snippet OMZP::jake-node` | pass |  |
| jenv | `zinit snippet OMZP::jenv` | pass | not installed here: `jenv` |
| jfrog | `zinit snippet OMZP::jfrog` | pass |  |
| jhbuild | `zinit snippet OMZP::jhbuild` | pass |  |
| jira | `zinit snippet OMZL::functions.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::jira` | pass |  |
| jj | `zinit snippet OMZP::jj` | pass | not installed here: `jj` |
| jruby | `zinit snippet OMZP::jruby` | pass |  |
| jsontools | `zinit snippet OMZP::jsontools` | pass |  |
| juju | `zinit ice svn`<br>`zinit snippet OMZP::juju` | pass | not installed here: `juju` |
| jump | `zinit snippet OMZP::jump` | pass |  |
| k9s | `zinit snippet OMZP::k9s` | pass | not installed here: `k9s` |
| kamal | `zinit ice svn`<br>`zinit snippet OMZP::kamal` | pass | not installed here: `kamal` |
| kate | `zinit snippet OMZP::kate` | pass |  |
| keychain | `zinit snippet OMZP::keychain` | skip | needs `keychain`, which is not installed here. The plugin returns 1 at its guard |
| kind | `zinit snippet OMZP::kind` | pass | not installed here: `kind` |
| kitchen | `zinit ice as"completion"`<br>`zinit snippet OMZP::kitchen/_kitchen` | pass |  |
| kitty | `zinit snippet OMZP::kitty` | pass |  |
| kn | `zinit snippet OMZP::kn` | pass | not installed here: `kn` |
| knife | `zinit ice as"completion"`<br>`zinit snippet OMZP::knife/_knife` | pass |  |
| knife_ssh | `zinit snippet OMZP::knife_ssh` | pass |  |
| kompose | `zinit snippet OMZP::kompose` | pass | not installed here: `kompose` |
| kops | `zinit snippet OMZP::kops` | pass | not installed here: `kops` |
| kube-ps1 | `zinit snippet OMZP::kube-ps1` | pass |  |
| kubectl | `zinit snippet OMZP::kubectl` | pass |  |
| kubectx | `zinit snippet OMZL::async_prompt.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::kubectx` | pass |  |
| lando | `zinit snippet OMZP::lando` | pass |  |
| laravel | `zinit ice svn`<br>`zinit snippet OMZP::laravel` | pass |  |
| laravel4 | `zinit ice svn id-as"laravel"`<br>`zinit snippet OMZP::laravel`<br>`zinit snippet OMZP::laravel4` | pass | loads. Prints the upstream deprecation warning. Use `OMZP::laravel` |
| laravel5 | `zinit ice svn id-as"laravel"`<br>`zinit snippet OMZP::laravel`<br>`zinit snippet OMZP::laravel5` | pass | loads. Prints the upstream deprecation warning. Use `OMZP::laravel` |
| last-working-dir | `zinit snippet OMZP::last-working-dir` | pass |  |
| lein | `zinit ice as"completion"`<br>`zinit snippet OMZP::lein/_lein` | pass |  |
| lighthouse | `zinit snippet OMZL::functions.zsh`<br>`zinit snippet OMZP::lighthouse` | pass |  |
| localstack | `zinit ice svn`<br>`zinit snippet OMZP::localstack` | pass |  |
| logcli | `zinit snippet OMZP::logcli` | pass | not installed here: `logcli` |
| lol | `zinit snippet OMZP::lol` | pass |  |
| lpass | `zinit ice as"completion"`<br>`zinit snippet OMZP::lpass/_lpass` | pass |  |
| lxd | `zinit snippet OMZP::lxd` | pass |  |
| macos | `zinit snippet OMZL::functions.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::macos` | pass |  |
| macports | `zinit ice svn`<br>`zinit snippet OMZP::macports` | pass | not installed here: `port` |
| magic-enter | `zinit snippet OMZP::magic-enter` | pass | not installed here: `jj` |
| man | `zinit snippet OMZP::man` | pass |  |
| marked2 | `zinit snippet OMZP::marked2` | pass |  |
| marktext | `zinit snippet OMZP::marktext` | pass |  |
| mercurial | `zinit snippet OMZP::mercurial` | pass |  |
| meteor | `zinit ice svn`<br>`zinit snippet OMZP::meteor` | pass |  |
| microk8s | `zinit snippet OMZP::microk8s` | pass | not installed here: `microk8s.helm`, `microk8s.kubectl` |
| minikube | `zinit snippet OMZP::minikube` | pass | not installed here: `minikube` |
| mise | `zinit snippet OMZP::mise` | skip | needs `mise`, which is not installed here. The plugin returns 1 at its guard |
| mix | `zinit ice as"completion"`<br>`zinit snippet OMZP::mix/_mix` | pass |  |
| mix-fast | `zinit snippet OMZP::mix-fast` | pass |  |
| molecule | `zinit snippet OMZP::molecule` | pass | not installed here: `molecule` |
| mongo-atlas | `zinit snippet OMZP::mongo-atlas` | pass | not installed here: `atlas` |
| mongocli | `zinit snippet OMZP::mongocli` | pass |  |
| mosh | `zinit snippet OMZP::mosh` | pass |  |
| multipass | `zinit ice svn`<br>`zinit snippet OMZP::multipass` | pass |  |
| mvn | `zinit snippet OMZP::mvn` | pass |  |
| mysql-macports | `zinit snippet OMZP::mysql-macports` | pass |  |
| n98-magerun | `zinit snippet OMZP::n98-magerun` | pass |  |
| nanoc | `zinit ice svn`<br>`zinit snippet OMZP::nanoc` | pass |  |
| nats | `zinit snippet OMZP::nats` | pass | not installed here: `nats`, `nsc` |
| nestjs | `zinit snippet OMZP::nestjs` | pass | not installed here: `nest` |
| ng | `zinit ice as"completion"`<br>`zinit snippet OMZP::ng/_ng` | pass |  |
| ngrok | `zinit snippet OMZP::ngrok` | pass | not installed here: `ngrok` |
| nmap | `zinit snippet OMZP::nmap` | pass |  |
| node | `zinit snippet OMZL::functions.zsh`<br>`zinit snippet OMZP::node` | pass |  |
| nodenv | `zinit snippet OMZP::nodenv` | pass | not installed here: `nodenv` |
| nomad | `zinit ice as"completion"`<br>`zinit snippet OMZP::nomad/_nomad` | pass |  |
| npm | `zinit snippet OMZP::npm` | pass |  |
| nvm | `zinit snippet OMZP::nvm` | pass |  |
| oc | `zinit snippet OMZP::oc` | pass | not installed here: `oc` |
| octozen | `zinit snippet OMZP::octozen` | pass |  |
| ollama | `zinit ice svn`<br>`zinit snippet OMZP::ollama` | pass |  |
| opencode | `zinit snippet OMZP::opencode` | pass |  |
| opentofu | `zinit snippet OMZP::opentofu` | pass |  |
| operator-sdk | `zinit snippet OMZP::operator-sdk` | pass | not installed here: `operator-sdk` |
| otp | `zinit snippet OMZL::clipboard.zsh`<br>`zinit snippet OMZP::otp` | pass | not installed here: `oathtool` |
| pass | `zinit ice as"completion"`<br>`zinit snippet OMZP::pass/_pass` | pass |  |
| pass-cli | `zinit snippet OMZP::pass-cli` | pass | not installed here: `pass-cli` |
| paver | `zinit snippet OMZP::paver` | pass |  |
| pep8 | `zinit ice as"completion"`<br>`zinit snippet OMZP::pep8/_pep8` | pass |  |
| per-directory-history | `zinit ice svn`<br>`zinit snippet OMZP::per-directory-history` | pass |  |
| percol | `zinit snippet OMZP::percol` | skip | needs `percol`, which is not installed here. The plugin returns 1 at its guard |
| perl | `zinit snippet OMZP::perl` | pass |  |
| perms | `zinit snippet OMZP::perms` | pass |  |
| phing | `zinit snippet OMZP::phing` | pass |  |
| pip | `zinit ice svn`<br>`zinit snippet OMZP::pip` | pass | not installed here: `pip` |
| pipenv | `zinit snippet OMZP::pipenv` | pass | not installed here: `pipenv`, `register-python-argcomplete` |
| pj | `zinit snippet OMZP::pj` | pass |  |
| please | `zinit snippet OMZP::please` | pass | not installed here: `plz` |
| pm2 | `zinit ice svn`<br>`zinit snippet OMZP::pm2` | pass |  |
| pod | `zinit ice as"completion"`<br>`zinit snippet OMZP::pod/_pod` | pass |  |
| podman | `zinit snippet OMZP::podman` | pass | not installed here: `podman` |
| poetry | `zinit snippet OMZP::poetry` | pass | not installed here: `poetry` |
| poetry-env | `zinit snippet OMZP::poetry-env` | pass |  |
| postgres | `zinit snippet OMZP::postgres` | pass |  |
| pow | `zinit snippet OMZP::pow` | pass |  |
| powder | `zinit ice as"completion"`<br>`zinit snippet OMZP::powder/_powder` | pass |  |
| powify | `zinit ice as"completion"`<br>`zinit snippet OMZP::powify/_powify` | pass |  |
| pre-commit | `zinit snippet OMZP::pre-commit` | pass | not installed here: `prek` |
| procs | `zinit snippet OMZP::procs` | pass | not installed here: `procs` |
| profiles | `zinit snippet OMZP::profiles` | pass |  |
| pulumi | `zinit snippet OMZP::pulumi` | pass | not installed here: `pulumi` |
| pyenv | `zinit snippet OMZP::pyenv` | pass | not installed here: `pyenv` |
| pylint | `zinit ice svn`<br>`zinit snippet OMZP::pylint` | pass |  |
| python | `zinit snippet OMZP::python` | pass |  |
| qodana | `zinit snippet OMZP::qodana` | pass | not installed here: `qodana` |
| qrcode | `zinit snippet OMZP::qrcode` | pass |  |
| rails | `zinit ice svn`<br>`zinit snippet OMZP::rails` | pass |  |
| rake | `zinit snippet OMZP::rake` | pass |  |
| rake-fast | `zinit snippet OMZP::rake-fast` | pass |  |
| rand-quote | `zinit snippet OMZP::rand-quote` | pass |  |
| rbenv | `zinit snippet OMZP::rbenv` | pass | not installed here: `rbenv` |
| rbw | `zinit snippet OMZL::clipboard.zsh`<br>`zinit snippet OMZP::rbw` | pass | not installed here: `rbw` |
| rclone | `zinit snippet OMZP::rclone` | pass | not installed here: `rclone` |
| react-native | `zinit ice svn`<br>`zinit snippet OMZP::react-native` | pass |  |
| rebar | `zinit ice as"completion"`<br>`zinit snippet OMZP::rebar/_rebar` | pass |  |
| redis-cli | `zinit ice as"completion"`<br>`zinit snippet OMZP::redis-cli/_redis-cli` | pass |  |
| repo | `zinit ice svn`<br>`zinit snippet OMZP::repo` | pass |  |
| ros | `zinit ice as"completion"`<br>`zinit snippet OMZP::ros/_ros` | pass |  |
| rsync | `zinit snippet OMZP::rsync` | pass |  |
| ruby | `zinit snippet OMZP::ruby` | pass |  |
| ruff | `zinit snippet OMZP::ruff` | pass | not installed here: `ruff` |
| rust | `zinit ice svn`<br>`zinit snippet OMZP::rust` | pass | not installed here: `rustup` |
| rvm | `zinit snippet OMZP::rvm` | pass |  |
| safe-paste | `zinit snippet OMZL::key-bindings.zsh`<br>`zinit snippet OMZP::safe-paste` | pass |  |
| salt | `zinit ice as"completion"`<br>`zinit snippet OMZP::salt/_salt` | pass |  |
| samtools | `zinit ice as"completion"`<br>`zinit snippet OMZP::samtools/_samtools` | pass |  |
| sbt | `zinit ice svn`<br>`zinit snippet OMZP::sbt` | pass |  |
| scala | `zinit ice as"completion"`<br>`zinit snippet OMZP::scala/_scala` | pass |  |
| scd | `zinit ice svn atinit'fpath+=( $ZINIT[SNIPPETS_DIR]/OMZP::scd )'`<br>`zinit snippet OMZP::scd` | pass |  |
| screen | `zinit snippet OMZP::screen` | pass |  |
| scw | `zinit snippet OMZP::scw` | pass | not installed here: `scw` |
| sdk | `zinit snippet OMZP::sdk` | pass |  |
| sfdx | `zinit ice as"completion"`<br>`zinit snippet OMZP::sfdx/_sfdx` | pass |  |
| sfffe | `zinit snippet OMZP::sfffe` | skip | needs `ack`, which is not installed here |
| shell-proxy | `zinit ice svn`<br>`zinit snippet OMZP::shell-proxy` | pass |  |
| shopify | `zinit ice svn`<br>`zinit snippet OMZP::shopify` | pass | not installed here: `shopify` |
| shrink-path | `zinit snippet OMZP::shrink-path` | pass |  |
| sigstore | `zinit snippet OMZP::sigstore` | pass |  |
| singlechar | `zinit snippet OMZL::functions.zsh`<br>`zinit snippet OMZP::singlechar` | pass |  |
| skaffold | `zinit snippet OMZP::skaffold` | pass | not installed here: `skaffold` |
| snap | `zinit snippet OMZP::snap` | pass |  |
| sops | `zinit snippet OMZP::sops` | pass | not installed here: `sops` |
| spackenv | `zinit snippet OMZP::spackenv` | pass |  |
| spring | `zinit ice as"completion"`<br>`zinit snippet OMZP::spring/_spring` | pass |  |
| sprite | `zinit snippet OMZP::sprite` | pass | not installed here: `sprite` |
| sprunge | `zinit snippet OMZP::sprunge` | pass |  |
| ssh | `zinit snippet OMZP::ssh` | pass |  |
| ssh-agent | `zinit snippet OMZP::ssh-agent` | pass |  |
| stack | `zinit snippet OMZP::stack` | skip | needs `stack`, which is not installed here. The plugin returns 1 at its guard |
| starship | `zinit snippet OMZP::starship` | skip | needs `starship`, which is not installed here |
| stripe | `zinit snippet OMZP::stripe` | pass | not installed here: `stripe` |
| sublime | `zinit snippet OMZP::sublime` | pass | not installed here: `subl` |
| sublime-merge | `zinit snippet OMZP::sublime-merge` | pass |  |
| sudo | `zinit snippet OMZP::sudo` | pass |  |
| supervisor | `zinit ice svn`<br>`zinit snippet OMZP::supervisor` | pass |  |
| suse | `zinit snippet OMZP::suse` | pass |  |
| svcat | `zinit snippet OMZP::svcat` | pass | not installed here: `svcat` |
| svn | `zinit snippet OMZL::functions.zsh`<br>`zinit snippet OMZP::svn` | pass |  |
| svn-fast-info | `zinit snippet OMZL::functions.zsh`<br>`zinit snippet OMZP::svn-fast-info` | pass |  |
| swiftpm | `zinit ice svn`<br>`zinit snippet OMZP::swiftpm` | pass |  |
| symfony | `zinit ice svn`<br>`zinit snippet OMZP::symfony` | pass |  |
| symfony2 | `zinit ice svn id-as"symfony"`<br>`zinit snippet OMZP::symfony`<br>`zinit snippet OMZP::symfony2` | pass | loads. Prints the upstream deprecation warning. Use `OMZP::symfony` |
| symfony6 | `zinit ice svn id-as"symfony"`<br>`zinit snippet OMZP::symfony`<br>`zinit snippet OMZP::symfony6` | pass | loads. Prints the upstream deprecation warning. Use `OMZP::symfony` |
| systemadmin | `zinit snippet OMZP::systemadmin` | pass | not installed here: `ip`, `ss` |
| systemd | `zinit snippet OMZP::systemd` | pass |  |
| tailscale | `zinit snippet OMZP::tailscale` | pass | not installed here: `tailscale` |
| talosctl | `zinit snippet OMZP::talosctl` | pass | not installed here: `talosctl` |
| task | `zinit snippet OMZP::task` | pass | not installed here: `task` |
| taskwarrior | `zinit ice svn`<br>`zinit snippet OMZP::taskwarrior` | pass |  |
| term_tab | `zinit snippet OMZP::term_tab` | pass |  |
| terminitor | `zinit ice as"completion"`<br>`zinit snippet OMZP::terminitor/_terminitor` | pass |  |
| terraform | `zinit ice svn`<br>`zinit snippet OMZP::terraform` | pass | not installed here: `terraform-docs` |
| terragrunt | `zinit snippet OMZP::terragrunt` | pass |  |
| textastic | `zinit snippet OMZP::textastic` | pass |  |
| textmate | `zinit snippet OMZP::textmate` | pass |  |
| thefuck | `zinit snippet OMZP::thefuck` | skip | needs `thefuck`, which is not installed here |
| themes | `zinit snippet OMZP::themes` | pass |  |
| thor | `zinit ice as"completion"`<br>`zinit snippet OMZP::thor/_thor` | pass |  |
| tig | `zinit snippet OMZP::tig` | pass |  |
| timer | `zinit snippet OMZP::timer` | pass |  |
| timoni | `zinit snippet OMZP::timoni` | pass | not installed here: `timoni` |
| tldr | `zinit snippet OMZP::tldr` | pass |  |
| tmux | `zinit ice svn`<br>`zinit snippet OMZP::tmux` | pass |  |
| tmux-cssh | `zinit ice as"completion"`<br>`zinit snippet OMZP::tmux-cssh/_tmux-cssh` | pass |  |
| tmuxinator | `zinit ice svn`<br>`zinit snippet OMZP::tmuxinator` | pass |  |
| toolbox | `zinit snippet OMZP::toolbox` | pass |  |
| torrent | `zinit snippet OMZP::torrent` | pass |  |
| transfer | `zinit snippet OMZP::transfer` | pass |  |
| tt | `zinit snippet OMZP::tt` | pass |  |
| tugboat | `zinit ice as"completion"`<br>`zinit snippet OMZP::tugboat/_tugboat` | pass |  |
| ubuntu | `zinit snippet OMZP::ubuntu` | pass | not installed here: `apt`, `apt-fast` |
| ufw | `zinit ice as"completion"`<br>`zinit snippet OMZP::ufw/_ufw` | pass |  |
| universalarchive | `zinit ice svn`<br>`zinit snippet OMZP::universalarchive` | pass | not installed here: `7z`, `7za`, `7zz` |
| urltools | `zinit snippet OMZP::urltools` | pass |  |
| uv | `zinit snippet OMZP::uv` | pass |  |
| uv-env | `zinit snippet OMZP::uv-env` | pass |  |
| vagrant | `zinit ice svn`<br>`zinit snippet OMZP::vagrant` | pass |  |
| vagrant-prompt | `zinit snippet OMZP::vagrant-prompt` | pass |  |
| vault | `zinit snippet OMZP::vault` | pass | not installed here: `vault` |
| vi-mode | `zinit snippet OMZL::clipboard.zsh`<br>`zinit snippet OMZP::vi-mode` | pass |  |
| vim-interaction | `zinit snippet OMZP::vim-interaction` | pass |  |
| virtualenv | `zinit snippet OMZP::virtualenv` | pass |  |
| virtualenvwrapper | `zinit snippet OMZP::virtualenvwrapper` | skip | needs `virtualenvwrapper.sh`, which is not installed here |
| volta | `zinit snippet OMZP::volta` | pass | not installed here: `volta` |
| vscode | `zinit snippet OMZP::vscode` | skip | needs `code`, which is not installed here. The plugin returns 1 at its guard |
| vundle | `zinit snippet OMZP::vundle` | pass |  |
| wakeonlan | `zinit ice svn`<br>`zinit snippet OMZP::wakeonlan` | pass | not installed here: `wakeonlan` |
| watson | `zinit ice as"completion"`<br>`zinit snippet OMZP::watson/_watson` | pass | not installed here: `watson` |
| wd | `zinit ice svn`<br>`zinit snippet OMZP::wd` | pass | not installed here: `xdg-open` |
| web-search | `zinit snippet OMZL::functions.zsh`<br>`zinit snippet OMZP::web-search` | pass |  |
| wp-cli | `zinit snippet OMZP::wp-cli` | pass |  |
| xcode | `zinit ice svn`<br>`zinit snippet OMZP::xcode` | pass |  |
| yarn | `zinit ice svn`<br>`zinit snippet OMZP::yarn` | pass |  |
| yii | `zinit snippet OMZP::yii` | pass |  |
| yii2 | `zinit snippet OMZP::yii2` | pass |  |
| yum | `zinit snippet OMZP::yum` | pass |  |
| z | `zinit ice svn`<br>`zinit snippet OMZP::z` | pass |  |
| zbell | `zinit snippet OMZP::zbell` | pass |  |
| zellij | `zinit snippet OMZP::zellij` | pass | not installed here: `zellij` |
| zeus | `zinit ice svn`<br>`zinit snippet OMZP::zeus` | skip | needs `zeus`, which is not installed here |
| zoxide | `zinit snippet OMZP::zoxide` | skip | needs `zoxide`, which is not installed here |
| zsh-autosuggestions | `zinit ice svn`<br>`zinit snippet OMZP::zsh-autosuggestions` | pass |  |
| zsh-interactive-cd | `zinit snippet OMZL::key-bindings.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::zsh-interactive-cd` | pass |  |
| zsh-navigation-tools | `zinit ice svn`<br>`zinit snippet OMZP::zsh-navigation-tools` | pass |  |
| zsh-patina | `zinit snippet OMZP::zsh-patina` | pass |  |
| zsh-syntax-highlighting | `zinit ice svn`<br>`zinit snippet OMZP::zsh-syntax-highlighting` | pass |  |

## Oh My Zsh themes

143 themes: 142 pass, 1 skip. Each recipe goes after the common lines shown above.

| Name | Recipe | Result | Note |
| --- | --- | --- | --- |
| 3den | `zinit snippet OMZT::3den` | pass |  |
| Soliah | `zinit snippet OMZT::Soliah` | pass |  |
| adben | `zinit snippet OMZT::adben` | pass |  |
| af-magic | `zinit snippet OMZT::af-magic` | pass |  |
| afowler | `zinit snippet OMZT::afowler` | pass |  |
| agnoster | `zinit snippet OMZT::agnoster` | pass |  |
| alanpeabody | `zinit snippet OMZT::alanpeabody` | pass |  |
| amuse | `zinit snippet OMZT::amuse` | pass |  |
| apple | `zinit snippet OMZT::apple` | pass |  |
| arrow | `zinit snippet OMZT::arrow` | pass |  |
| aussiegeek | `zinit snippet OMZT::aussiegeek` | pass |  |
| avit | `zinit snippet OMZT::avit` | pass |  |
| awesomepanda | `zinit snippet OMZT::awesomepanda` | pass |  |
| bira | `zinit snippet OMZT::bira` | pass |  |
| blinks | `zinit snippet OMZT::blinks` | pass |  |
| bureau | `zinit snippet OMZL::nvm.zsh`<br>`zinit snippet OMZT::bureau` | pass |  |
| candy | `zinit snippet OMZT::candy` | pass |  |
| candy-kingdom | `zinit snippet OMZT::candy-kingdom` | pass |  |
| clean | `zinit snippet OMZT::clean` | pass |  |
| cloud | `zinit snippet OMZT::cloud` | pass |  |
| crcandy | `zinit snippet OMZT::crcandy` | pass |  |
| crunch | `zinit snippet OMZT::crunch` | pass |  |
| cypher | `zinit snippet OMZT::cypher` | pass |  |
| dallas | `zinit snippet OMZT::dallas` | pass |  |
| darkblood | `zinit snippet OMZT::darkblood` | pass |  |
| daveverwer | `zinit snippet OMZT::daveverwer` | pass |  |
| dieter | `zinit snippet OMZT::dieter` | pass |  |
| dogenpunk | `zinit snippet OMZT::dogenpunk` | pass |  |
| dpoggi | `zinit snippet OMZT::dpoggi` | pass |  |
| dst | `zinit snippet OMZT::dst` | pass |  |
| dstufft | `zinit snippet OMZT::dstufft` | pass |  |
| duellj | `zinit snippet OMZT::duellj` | pass |  |
| eastwood | `zinit snippet OMZT::eastwood` | pass |  |
| edvardm | `zinit snippet OMZT::edvardm` | pass |  |
| emotty | `zinit snippet OMZL::functions.zsh`<br>`zinit snippet OMZL::termsupport.zsh`<br>`zinit ice svn`<br>`zinit snippet OMZP::emoji`<br>`zinit ice svn`<br>`zinit snippet OMZP::emotty`<br>`zinit snippet OMZT::emotty` | pass |  |
| essembeh | `zinit snippet OMZT::essembeh` | pass |  |
| evan | `zinit snippet OMZT::evan` | pass |  |
| fino | `zinit snippet OMZT::fino` | pass |  |
| fino-time | `zinit snippet OMZT::fino-time` | pass |  |
| fishy | `zinit snippet OMZT::fishy` | pass |  |
| flazz | `zinit snippet OMZT::flazz` | pass |  |
| fletcherm | `zinit snippet OMZT::fletcherm` | pass |  |
| fox | `zinit snippet OMZT::fox` | pass |  |
| frisk | `zinit snippet OMZL::bzr.zsh`<br>`zinit snippet OMZT::frisk` | pass |  |
| frontcube | `zinit snippet OMZT::frontcube` | pass |  |
| funky | `zinit snippet OMZT::funky` | pass |  |
| fwalch | `zinit snippet OMZT::fwalch` | pass |  |
| gallifrey | `zinit snippet OMZT::gallifrey` | pass |  |
| gallois | `zinit snippet OMZT::gallois` | pass |  |
| garyblessington | `zinit snippet OMZT::garyblessington` | pass |  |
| gentoo | `zinit snippet OMZT::gentoo` | pass |  |
| geoffgarside | `zinit snippet OMZT::geoffgarside` | pass |  |
| gianu | `zinit snippet OMZT::gianu` | pass |  |
| gnzh | `zinit snippet OMZT::gnzh` | pass |  |
| gozilla | `zinit snippet OMZT::gozilla` | pass |  |
| half-life | `zinit snippet OMZT::half-life` | pass |  |
| humza | `zinit snippet OMZT::humza` | pass |  |
| imajes | `zinit snippet OMZT::imajes` | pass |  |
| intheloop | `zinit snippet OMZT::intheloop` | pass |  |
| itchy | `zinit snippet OMZT::itchy` | pass |  |
| jaischeema | `zinit snippet OMZT::jaischeema` | pass |  |
| jbergantine | `zinit snippet OMZT::jbergantine` | pass |  |
| jispwoso | `zinit snippet OMZT::jispwoso` | pass |  |
| jnrowe | `zinit snippet OMZT::jnrowe` | pass |  |
| jonathan | `zinit snippet OMZT::jonathan` | pass |  |
| josh | `zinit snippet OMZT::josh` | pass |  |
| jreese | `zinit snippet OMZT::jreese` | pass |  |
| jtriley | `zinit snippet OMZT::jtriley` | pass |  |
| juanghurtado | `zinit snippet OMZT::juanghurtado` | pass |  |
| junkfood | `zinit snippet OMZT::junkfood` | pass |  |
| kafeitu | `zinit snippet OMZT::kafeitu` | pass |  |
| kardan | `zinit snippet OMZT::kardan` | pass |  |
| kennethreitz | `zinit snippet OMZT::kennethreitz` | pass |  |
| kiwi | `zinit snippet OMZT::kiwi` | pass |  |
| kolo | `zinit snippet OMZT::kolo` | pass |  |
| kphoen | `zinit snippet OMZT::kphoen` | pass |  |
| lambda | `zinit snippet OMZT::lambda` | pass |  |
| linuxonly | `zinit snippet OMZT::linuxonly` | pass |  |
| lukerandall | `zinit snippet OMZT::lukerandall` | pass |  |
| macovsky | `zinit snippet OMZT::macovsky` | pass |  |
| macovsky-ruby | `zinit snippet OMZT::macovsky` | pass |  |
| maran | `zinit snippet OMZT::maran` | pass |  |
| mgutz | `zinit snippet OMZT::mgutz` | pass |  |
| mh | `zinit snippet OMZT::mh` | pass |  |
| michelebologna | `zinit snippet OMZT::michelebologna` | pass |  |
| mikeh | `zinit snippet OMZT::mikeh` | pass |  |
| miloshadzic | `zinit snippet OMZT::miloshadzic` | pass |  |
| minimal | `zinit snippet OMZT::minimal` | pass |  |
| mira | `zinit snippet OMZL::nvm.zsh`<br>`zinit snippet OMZT::mira` | pass |  |
| mlh | `zinit snippet OMZT::mlh` | pass |  |
| mortalscumbag | `zinit snippet OMZT::mortalscumbag` | pass |  |
| mrtazz | `zinit snippet OMZT::mrtazz` | pass |  |
| murilasso | `zinit snippet OMZT::murilasso` | pass |  |
| muse | `zinit snippet OMZT::muse` | pass |  |
| nanotech | `zinit snippet OMZT::nanotech` | pass |  |
| nebirhos | `zinit snippet OMZT::nebirhos` | pass |  |
| nicoulaj | `zinit snippet OMZT::nicoulaj` | pass |  |
| norm | `zinit snippet OMZT::norm` | pass |  |
| obraun | `zinit snippet OMZT::obraun` | pass |  |
| oldgallois | `zinit snippet OMZT::oldgallois` | pass |  |
| peepcode | `zinit snippet OMZT::peepcode` | pass |  |
| philips | `zinit snippet OMZT::philips` | pass |  |
| pmcgee | `zinit snippet OMZT::pmcgee` | pass |  |
| pygmalion | `zinit snippet OMZT::pygmalion` | pass |  |
| pygmalion-virtualenv | `zinit snippet OMZT::pygmalion-virtualenv` | pass |  |
| random | `zinit snippet OMZT::random` | skip | picks a file from `$ZSH/themes`, a directory that zinit does not create |
| re5et | `zinit snippet OMZT::re5et` | pass |  |
| refined | `zinit snippet OMZT::refined` | pass |  |
| rgm | `zinit snippet OMZT::rgm` | pass |  |
| risto | `zinit snippet OMZT::risto` | pass |  |
| rixius | `zinit snippet OMZT::rixius` | pass |  |
| rkj | `zinit snippet OMZT::rkj` | pass |  |
| rkj-repos | `zinit snippet OMZT::rkj-repos` | pass |  |
| robbyrussell | `zinit snippet OMZT::robbyrussell` | pass |  |
| sammy | `zinit snippet OMZT::sammy` | pass |  |
| simonoff | `zinit snippet OMZT::simonoff` | pass |  |
| simple | `zinit snippet OMZT::simple` | pass |  |
| skaro | `zinit snippet OMZT::skaro` | pass |  |
| smt | `zinit snippet OMZT::smt` | pass |  |
| sonicradish | `zinit snippet OMZT::sonicradish` | pass |  |
| sorin | `zinit snippet OMZT::sorin` | pass |  |
| sporty_256 | `zinit snippet OMZT::sporty_256` | pass |  |
| steeef | `zinit snippet OMZT::steeef` | pass |  |
| strug | `zinit snippet OMZT::strug` | pass |  |
| sunaku | `zinit snippet OMZT::sunaku` | pass |  |
| sunrise | `zinit snippet OMZT::sunrise` | pass |  |
| superjarin | `zinit snippet OMZT::superjarin` | pass |  |
| suvash | `zinit snippet OMZT::suvash` | pass |  |
| takashiyoshida | `zinit snippet OMZT::takashiyoshida` | pass |  |
| terminalparty | `zinit snippet OMZT::terminalparty` | pass |  |
| theunraveler | `zinit snippet OMZT::theunraveler` | pass |  |
| tjkirch | `zinit snippet OMZT::tjkirch` | pass |  |
| tjkirch_mod | `zinit snippet OMZT::tjkirch_mod` | pass |  |
| tonotdo | `zinit snippet OMZT::tonotdo` | pass |  |
| trapd00r | `zinit snippet OMZT::trapd00r` | pass |  |
| wedisagree | `zinit snippet OMZT::wedisagree` | pass |  |
| wezm | `zinit snippet OMZT::wezm` | pass |  |
| wezm+ | `zinit snippet OMZT::wezm+` | pass |  |
| wuffers | `zinit snippet OMZT::wuffers` | pass |  |
| xiong-chiamiov | `zinit snippet OMZT::xiong-chiamiov` | pass |  |
| xiong-chiamiov-plus | `zinit snippet OMZT::xiong-chiamiov-plus` | pass |  |
| ys | `zinit snippet OMZT::ys` | pass |  |
| zhann | `zinit snippet OMZT::zhann` | pass |  |

## zsh-users plugins

6 plugins: 6 pass.

| Name | Recipe | Result | Note |
| --- | --- | --- | --- |
| zaw | `zinit light zsh-users/zaw` | pass |  |
| zsh-apple-touchbar | `zinit light zsh-users/zsh-apple-touchbar` | pass |  |
| zsh-autosuggestions | `zinit light zsh-users/zsh-autosuggestions` | pass |  |
| zsh-completions | `zinit ice blockf atpull'zinit creinstall -q .'`<br>`zinit light zsh-users/zsh-completions` | pass |  |
| zsh-history-substring-search | `zinit light zsh-users/zsh-history-substring-search` | pass |  |
| zsh-syntax-highlighting | `zinit light zsh-users/zsh-syntax-highlighting` | pass |  |

## zsh-users repositories that are not plugins

| Repository | Reason |
| --- | --- |
| zsh | mirror of the zsh source code |
| fizsh | a shell front end with its own installer |
| antigen | a plugin manager |
| zsh-docker | Docker images of zsh versions |
| .github | organization profile page |
