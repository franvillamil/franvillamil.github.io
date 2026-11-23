# Setting up a new macOS environment

This is my own guide to set up a new mac computer. It covers the basics for code development (shell, git, R, Latex, code editor, etc) and some other useful applications for academic research.

- [Basics](#basics)
- [Shell and iTerm2](#shell-and-iterm2)
- [Git](#git)
- [R installation](#r-installation)
- [Code editor](#code-editor)
- [Latex](#latex)
- [Other software](#other-software)
- [Zotero](#zotero)
- [Extras](#extras)
- [LLM/AI Stuff](#llm/ai)
- [References](#references)

*Still TO-DO:* R stuff (gcc, spatial)

----
## Basics

Install XCode:

```shell
xcode-select -—install
```

Install Homebrew, and follow instructions in installation:

```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```


#### Annoying system settings

- Disable automatic spelling correction, word capitalisation, and full stop with double-space, in `Keyboard` > `Spelling`
- Enable 'Keyboard navigation' to move panels with `Tab`, in `Accessibility` > `Keyboard`


----
## Shell and iTerm2

Install iTerm2, and oh-my-zsh:

```shell
brew install --cask iterm2
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

In older versions installing `zsh` might be necessary. Also, if you get an error like `/Users/../.zshrc:source:75: no such file or directory: /Users/../.oh-my-zsh/oh-my-zsh.sh`, uninstall and install oh-my-zsh again.

Install Powerlevel10k theme, close iTerm2, open again and go through configuration wizard:

```shell
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc
```

**NOTE:**

- It's useful to give iTerm2 access to Full disk under Privacy settings, so as to avoid the `operation not permitted` when using `find`
- In Settings > Profiles > Keys, change a couple things so you can move through words with <kbd>alt</kbd> and arrows:
	- In <kbd>⌥</kbd><kbd>-></kbd>, change it to "Send Escape Sequence" and write "f" in Esc+
	- In <kbd>⌥</kbd><kbd><-</kbd>, change it to "Send Escape Sequence" and write "b" in Esc+


----
## Git

Install git via homebrew and check that version has changed been updated:

```shell
git --version
brew install git
git --version
```

If version doesn't change, try:

```shell
export PATH=/usr/local/bin:$PATH
git --version
```

Add cached credentials to log in locally (see [this guide](https://docs.github.com/en/get-started/getting-started-with-git/caching-your-github-credentials-in-git)):

```shell
brew install --cask git-credential-manager
```

Just clone any private repository to set it up. Maybe useful to do this afterwards:

```shell
git config --global user.name "Fran Villamil"
git config --global user.email francisco.villamil@uc3m.es
```

#### Extras

**Also install Github CLI (`gh`)**

```shell
brew install gh
```

**Get configurations from `configfiles`:**

Clone [configfiles](https://github.com/franvillamil/configfiles) repository and create symlinks for terminal and git:

```shell
cd
git clone https://github.com/franvillamil/configfiles
rm ~/.zshrc && ln -s ~/configfiles/.zshrc ~/.zshrc
rm ~/.p10k.zsh && ln -s ~/configfiles/.p10k.zsh ~/.p10k.zsh
ln -s ~/configfiles/.aliases ~/.oh-my-zsh/custom/aliases.zsh
rm ~/.gitconfig && ln -s configfiles/.gitconfig  ~/.gitconfig
```

**Note:** aliases go in a separate file (`.aliases`, pointed by a symlink in `.oh-my-zsh/custom/`), [see this thread](https://superuser.com/questions/1271179/sourcing-an-alias-file-in-oh-my-zsh-custom-folder).

**Get p4merge (optional):**

```
brew install --cask p4v
```

The configuration for git should already be in `configfiles`, but just in case, it is:

```
[diff]
    tool = p4mergetool
    renames = copies
    mnemonicprefix = true
[difftool "p4mergetool"]
    cmd = /Applications/p4merge.app/Contents/MacOS/p4merge "$LOCAL" "$REMOTE"
    keepBackup = false
    keepTemporaries = false
    trustExitCode = false
    prompt = false
 ```

----
## R installation

*Still TO-DO*:

- Makevars and gcc
- Spatial stuff, see [this](https://www.alexchubaty.com/post/2016-12-13-using-latest-gdal-macos/) and [this](https://www.alexchubaty.com/post/2020-01-08-using-latest-gdal-macos-redux/)

- **Important:** Do **NOT** install R through homebrew
- Use standard R installation, through [r-project.org](https://www.r-project.org)
- Change appearance colors
- Get configuration from `configfiles`:

```shell
ln -s ~/configfiles/.Rprofile ~/.Rprofile
ln -s ~/configfiles/.Renviron ~/.Renviron
```

#### `gcc` stuff for compilations in R (in case it's needed)

**NOTE:** check [this post](https://stackoverflow.com/a/43527031/2319134) before. Looks like macOS Ventura comes with `gcc` and `g++` 14, maybe it is enough to point to their location (by default in `/usr/bin/`) in a new `Makevars` file? Instead to download it through Homebrew ([see also this post](https://github.com/bernhardu/dvbcut-deb/issues/13)). But if I do want to do that, follow:

```brew install gcc```

And then add this to `Makevars`, but first check version of `gcc` and directories etc (perhaps need to create it: ```cd && mkdir .R && touch .R/Makevars```):

```
CC = gcc-12
CXX = g++-12
FLIBS = -L/opt/homebrew/lib/gcc/12/gcc/aarch64-apple-darwin20/12 -L/opt/homebrew/lib/gcc/12 -lgfortran -lquadmath -lm
```

#### Extra libraries to use in R

- *TODO:* spatial analyses, etc

## Code editor

I use **Sublime Text** with the following packages installed:

- `AutoFileName`
- `BracketHighlighter`
- `FileBrowser`
- `iOpener`
- `LaTeXSmartQuotes`
- `LaTeXTools`
- `Markdown Extended`
- `MarkdownPreview`
- `Package Control`
- `R-IDE`
- `SendCode`
- `SideBarEnhancements`
- `SublimeLinter-contrib-write-good`
- `Sync Settings`
- `Whitespace`
- `WordingStatus`
- `CiteBibtex`
- *and maybe others, which are keep in the configuration files*

Configuration is saved in a (private) [git repository](https://github.com/franvillamil/sublime_settings), which also enables syncing. In a new computer, just install `Package Control` and then clone the repository into the following folder, in a new folder called `User`:

```shell
cd Library/Application\ Support/Sublime\ Text/Packages
```

I also have the following aliases defined in `.zshrc`, to manage the settings folder (access, update, and upload) and open both files and current directories with Sublime Text:

```shell
alias stfolder="cd ~/Library/Application\ Support/Sublime\ Text/Packages/User"
alias updatest="cd ~/Library/Application\ Support/Sublime\ Text/Packages/User && gitfs && git pull"
alias uploadst="cd ~/Library/Application\ Support/Sublime\ Text/Packages/User && gitfs && gitacp"
alias subl='open -a "Sublime Text" "$@"'
alias openfs='open ${PWD} -a "Sublime Text"'
```



Alternatively, to make the `subl` command work:

```shell
sudo ln -s "/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" /usr/local/bin/subl
```

**Note (Sendcode):** `SendCode` settings are not stored in `/Packages/User/` but directly in `Packages` (why?), so they do not sync. It's possible that for code to be sent to the right app, you need to change `SendCode (OSX).sublime-settings`, e.g.:

```
    "r" : {
        "prog": "r",
        // turn bracketed_paste_mode on if radian or readline 7.0 is in use
        "bracketed_paste_mode": false
    },
```

----
## Latex

brew install --cask mactex
eval "$(/usr/libexec/path_helper)"

**NOTE:** I'm not sure it's the best idea to install it through homebrew, [see this post](https://tex.stackexchange.com/a/656177).

Probably **better to go directly to**: [MacTeX site](https://www.tug.org/mactex/mactex-download.html)


Also, install `bibtex-tidy` ([see this](https://github.com/FlamingTempura/bibtex-tidy)) (needs `npm`):

```{shell}
npm install -g bibtex-tidy
```

----
## Other software

```shell
brew install pandoc
brew install pandoc-crossref
brew install rar
brew install --cask skim
brew install --cask brave-browser
brew install --cask quicksilver
brew install --cask spectacle
brew install --cask modern-csv
brew install --cask spotify
brew install --cask autofirma
brew install --cask adobe-acrobat-reader
brew install --cask firefox
brew install --cask gimp
brew install --cask protonvpn
brew install --cask selfcontrol
brew install --cask skype
brew install --cask zoom
brew install --cask zotero
brew install --cask calibre
brew install --cask obsidian
brew install --cask dropbox
brew install --cask google-drive
brew install --cask proton-drive
brew install --cask docker
brew install node
brew install --cask notunes
brew install --cask betterdisplay
brew install gpsbabel
brew install pdftk-java
brew install --cask alt-tab
brew install --cask karabiner-elements
brew install bluesnooze
brew install fzf
brew install autojump
brew install fd
brew install tree
brew install ripgrep
brew install rga
brew install poppler ffmpeg
brew install lsd
brew install bat
brew install graphviz
brew install --cask aldente
brew install --cask coconutbattery
brew install --cask vlc
brew install gnumeric
pip install xlsx2csv
brew install httpie
brew install jq
brew install poppler # for pdf to txt
brew install ncdu # interactive du for checking file size, rm etc
```

- Probably want to switch from Spectacle to [Rectangle](https://github.com/rxhanson/Rectangle):

```shell
brew install --cask rectangle
```

Set ups to consider:

- Bluesnooze: open at login?
- Set up `fzf`

    * Add this to `.zshrc`:

```shell
    # Set up fzf key bindings and fuzzy completion
    source <(fzf --zsh)

    _fzf_compgen_path() {
      command fd --hidden --follow --exclude .git --exclude node_modules . "$1"
    }

    _fzf_compgen_dir() {
      command fd --type d --hidden --follow --exclude .git --exclude node_modules . "$1"
    }
```

    * And run: `export FZF_DEFAULT_COMMAND='fd --type f'`

**Other apps:**

- Also useful to install **Présentation.app**, `.pkg` available from their website: [iihm.imag.fr/blanch/software/osx-presentation/](http://iihm.imag.fr/blanch/software/osx-presentation/)
    * Check also [this](http://iihm.imag.fr/blanch/software/osx-presentation/#cl) to use it from the command line


#### Quick configurations

**Spectacle:**

- Allow access to app in Accesibility
- My key strokes:
	- Full screen: <kbd>⌥ alt</kbd> <kbd>⌘ cmd</kbd> + <kbd>F</kbd>
	- Left half and right half: <kbd>⌃ ctrl</kbd> <kbd>⌥ alt</kbd> <kbd>⌘ cmd</kbd> + <kbd><-</kbd> / <kbd>-></kbd>
	- Next display: <kbd>⌥ alt</kbd> <kbd>⌘ cmd</kbd> + <kbd>P</kbd>
	- Upper/lower right: <kbd>⌃ ctrl</kbd> <kbd>⌥ alt</kbd> <kbd>⌘ cmd</kbd> + <kbd>up arrow</kbd> / <kbd>down arrow</kbd>


**Quicksilver:**

- Allow access to app, iTerm2 plugin, set Catalog
- Keystrokes
	- Quicksilver: <kbd>⌘ cmd</kbd> + <kbd>Space</kbd>
	- Search in Finder: <kbd>⌥ alt</kbd> <kbd>⌘ cmd</kbd> + <kbd>Space</kbd>
	- Spotlight: <kbd>⌃ ctrl</kbd> <kbd>⌥ alt</kbd> <kbd>⌘ cmd</kbd> + <kbd>Space</kbd>


**Others:**

- Log in to Google Drive and Dropbox
- Install digital certificate
- Set noTunes [to launch at startup](https://github.com/tombonez/noTunes) (General > Login Items)

----
## Zotero

- Check [this post](https://ikashnitsky.phd/2024/zotero7/)
- Using mainly two plugins: [Better BibTex](https://retorque.re/zotero-better-bibtex/) and [Attanger](https://github.com/MuiseDestiny/zotero-attanger)
- Optionally a third one for tag management: [Zutilo](https://github.com/wshanks/Zutilo) 

**General preferences**

- `General`: Disable snapshots when importing from websites, Item header (citation, Nature)
- `Sync`: Setup sync account
- `Export`: Optional: style when exporting
- `Advanced`: Setup file directory (`zotero_library` in iCloud) and metadata directory (do *not* sync this)

**Better BibTex**

- Citation key formula: ```auth(0,1) + auth(0,2) + auth(0,3) + ":" + year```
- Field to omit from export: ```shorttitle,issn,urldate,abstract,langid,file,copyright,date-modified,date-added,doi,month```
- Quick-copy latex citation (command: ```citep```)
- Automatic export *on change*
- Set Library (```~/Dropbox/REF.bib```)

**Attanger**

- Choose root directory (```~/Downloads```)
- Destination path, subfolder:

```
{% raw %}
{{ authors max="1" case="lower" }}
{% endraw %}
```

- Filename ('Customize Filename Format...'):

```
{% raw %}
{{ authors max="1" suffix="_" case="snake" }}{{ year suffix="_" }}{{ title truncate="100" case="snake" }}
{% endraw %}
```


**Two more notes:**

- Maybe some of these setups changes when migrating to Zotero 9 or later
- Enable the API (in `Prefs > Advanced > Allow other applications...`)


----
##

#### Add python to PATH

Python3 should be installed by now in homebrew. Maybe check:

```shell
where python3
```

To check the versions installed, try `ls /opt/homebrew/opt/`. Also useful to check `brew info python`. ([See this](https://stackoverflow.com/a/52404561/2319134)).

Now add it to the PATH (careful with version):

```shell
echo 'export PATH=/opt/homebrew/opt/python@3.11/libexec/bin:$PATH' >> ~/.zprofile
source ~/.zprofile
```

Maybe it is useful to install a version manager, such as [`pyenv`](https://github.com/pyenv/pyenv):

```shell
brew update
brew install pyenv
```

And then:

```shell
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init - zsh)"' >> ~/.zshrc
```

#### File type defaults

Install [duti](https://github.com/moretension/duti/):

```shell
brew install duti
```

If you need to check the code for an application, assign it manually and then check the defaults with `duti`:

```shell
duti -x sh
```

And then change some defaults. First, `csv` files with Modern CSV:

```shell
duti -s net.galliumdigital.Modern-CSV .csv all
```

Skim for `pdf`:

```shell
duti -s net.sourceforge.skim-app.skim .pdf all
```

All plain text (txt, R, Markdown, shell, Latex) with Sublime Text:

```shell
duti -s com.sublimetext.4 .txt all
duti -s com.sublimetext.4 .md all
duti -s com.sublimetext.4 .R all
duti -s com.sublimetext.4 .tex all
duti -s com.sublimetext.4 .sh all
duti -s com.sublimetext.4 .zsh all
duti -s org.videolan.vlc .mp3 all
```

#### Keyboard shortcuts

<figure>
<img src="https://github.com/franvillamil/franvillamil.github.io/raw/master/posts/shortcuts.png">
<!-- <figcaption><b>Figure:</b> Keyboard application shortcuts</figcaption> -->
</figure>

----
## LLM/AI

### Ollama

```shell
brew install ollama
```

Remember to run the Ollama server so it runs, by `ollama serve`.

Install a light LLM and an embedding model:

```
ollama pull phi4-mini
ollama pull snowflake-arctic-embed2
```

### Open WebUI

```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```

And open by ```DATA_DIR=~/.open-webui uvx --python 3.11 open-webui@latest serve``` or adding an alias (already in [`configfiles/.aliases`](https://github.com/franvillamil/configfiles/blob/master/.aliases#L53)).

Check these references:

- [Open WebUI Docs - ]
- [Build your local AI](https://pahautelman.github.io/pahautelman-blog/tutorials/build-your-local-ai/build-your-local-ai/)
- [Supercharge Your Local AI with RAG and Custom Knowledge Bases](https://pahautelman.github.io/pahautelman-blog/tutorials/open-webui-rag/open-webui-rag/)
- [Beyond Text](https://pahautelman.github.io/pahautelman-blog/tutorials/open-webui-action-tools/open-webui-action-tools/)
- [YouTube: How to connect a LLM to Zotero for a private, local research assistant](https://www.youtube.com/watch?v=b2BSZfOtD_w)

### Claude Code

Add `settings.json` to `~/.claude/`, and write:

```json
{
  "permissions": {
    "deny": [
      "Bash(git commit*)",
      "Bash(git push*)"
    ]
  },
```


Install a couple plugins from [pchalasani/claude-code-tools](https://github.com/pchalasani/claude-code-tools):

```shell
claude plugin marketplace add pchalasani/claude-code-tools
claude plugin install "safety-hooks@cctools-plugins"
claude plugin install "workflow@cctools-plugins"
```

These are the [safety hooks](https://github.com/pchalasani/claude-code-tools/blob/main/plugins/safety-hooks/README.md) and some [workflow tools](https://github.com/pchalasani/claude-code-tools/blob/main/plugins/workflow/README.md).


**Note** (need to update this):

- MCP: filesystem (especially for Obsidian vault) and Zotero

----
## References

- See [this guide](https://sourabhbajaj.com/mac-setup)

