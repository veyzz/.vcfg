Configs
=====

Installation
------------
Requirements:

  - tmux **`>= 3.4`**
  - neovim **`>= 0.12.0`** with LuaJIT
  - bash **`>= 4.4`**
  - vim **`>= 8.1`** with +clipboard
  - fzf **`>= 0.59.0`**
  - git **`>= 2.19.0`**
  - bat, ag (the_silver_searcher), ripgrep, fd
  - GNU coreutils, curl, awk, perl, sed
  - python3 **`>= 3.6`**, curses
  - universal ctags if you want
  - clangd, pylsp if you want LSP support
  - lazygit if you want
  - xclip or xsel if you want
  - tree if you want
  - glow if you want

```
$ cd
$ git clone https://github.com/veyzz/.vcfg.git
$ .vcfg/install.sh
```

Disclaimer
------------
DO NOT USE unless you're veyzz.
Back up your dotfiles and global Git config first.
`install.sh` replaces files with symlinks and changes global Git settings.
