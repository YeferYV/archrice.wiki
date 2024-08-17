## `archrice/.local/bin/ResetArch` installs the following packages

| Pacman/AUR Dependencies                                                                         | Description                                          |
| :---------------------------------------------------------------------------------------------- | :--------------------------------------------------- |
| base                                                                                            | base packages like pacman                            |
| base-devel                                                                                      | needed for compiling packages and for yay            |
| [bat](https://github.com/sharkdp/bat)                                                           | pager with syntax highlighting                       |
| broadcom-wl                                                                                     | Broadcom wireless driver                             |
| [bspwm-git](https://github.com/baskerville/bspwm)                                               | window manager                                       |
| btrfs-progs                                                                                     | file system manipulation                             |
| [cht.sh-git](https://github.com/chubin/cheat.sh)                                                | command line cheat sheets                            |
| cronie                                                                                          | cron job scheduler                                   |
| [dmenu](https://wiki.archlinux.org/title/dmenu)                                                 | menu launcher                                        |
| dosfstools                                                                                      | fat file system support (for usb)                    |
| [dunst](https://github.com/dunst-project/dunst)                                                 | notification manager                                 |
| efibootmgr                                                                                      | to change boot order                                 |
| exfat-utils                                                                                     | exfat file system support (for usb)                  |
| [eza](https://github.com/eza-community/eza)                                                     | show icons with ls                                   |
| festival-us                                                                                     | text to speech                                       |
| [fzf](https://github.com/junegunn/fzf)                                                          | fuzzy finder                                         |
| gnome-keyring                                                                                   | required by some GUIs for sessions                   |
| grub                                                                                            | bootloader                                           |
| [imagemagick](https://github.com/ImageMagick/ImageMagick)                                       | for screenshots and pdf-to-image                     |
| [kanata-bin](https://github.com/jtroo/kanata)                                                   | keyboard layout                                      |
| [lazygit](https://github.com/jesseduffield/lazygit)                                             | git UI in the terminal                               |
| libnotify                                                                                       | to send notifications, provides `notify-send`        |
| [light](https://gitlab.com/dpeukert/light)                                                      | backlight for laptops                                |
| linux                                                                                           | kernel                                               |
| linux-firmware                                                                                  | drivers                                              |
| man-db                                                                                          | man pages                                            |
| mpc                                                                                             | commands to control mpd                              |
| mpd                                                                                             | music player daemon                                  |
| [mpv-mpris](https://github.com/mpv-player/mpv)                                                  | mpv with playerctl support                           |
| [ncmpcpp](https://wiki.archlinux.org/title/ncmpcpp)                                             | music player (mpd TUI)                               |
| [neovim](https://github.com/neovim/neovim)                                                      | text editor (neovim version 0.9 required)            |
| [network-manager-applet](https://wiki.archlinux.org/title/NetworkManager)                       | network applet in the status bar                     |
| [noto-fonts](https://fonts.google.com/noto)                                                     | fonts for chrome and most GUIs                       |
| [noto-fonts-emoji](https://github.com/googlefonts/noto-emoji)                                   | emojis for chrome and most GUIs                      |
| ntfs-3g                                                                                         | ntfs file system support (for Windows10)             |
| [picom](https://github.com/yshui/picom)                                                         | for transparency/blur windows                        |
| pipewire-pulse                                                                                  | for audio                                            |
| [polybar](https://github.com/polybar/polybar)                                                   | status bar                                           |
| [redshift](http://jonls.dk/redshift)                                                            | color temperature of screen                          |
| [ripdrag-git](https://github.com/nik012003/ripdrag)                                             | drag and drop files from yazi                        |
| [ripgrep](https://github.com/BurntSushi/ripgrep)                                                | search text in files                                 |
| [siji-git](https://github.com/stark/siji)                                                       | icons/fonts for polybar                              |
| [snapper](https://wiki.archlinux.org/title/Snapper)                                             | to make snapshots of btrfs file systems              |
| [starship](https://github.com/starship/starship/)                                               | shell prompt                                         |
| stow                                                                                            | to install dotfiles without symlinks repeated        |
| [sxhkd](https://github.com/baskerville/sxhkd)                                                   | to make window manager keymaps                       |
| [sxiv](https://github.com/xyb3rt/sxiv)                                                          | image viewer                                         |
| [ttf-firacode-nerd](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/FiraCode) | ligatures fonts support with icons                   |
| unclutter                                                                                       | to hide inactive cursor                              |
| [wezterm](https://github.com/wez/wezterm)                                                       | terminal emulator                                    |
| xclip                                                                                           | to copy/paste                                        |
| xf86-input-synaptics                                                                            | touchpad with extended features                      |
| xorg-server                                                                                     | graphical server                                     |
| xorg-xinit                                                                                      | starts the graphical server                          |
| xorg-xsetroot                                                                                   | for cursor shape                                     |
| xwallpaper                                                                                      | to set wallpaper                                     |
| [yay](https://github.com/Jguer/yay)                                                             | to install [AUR](https://aur.archlinux.org) packages |
| [yazi](https://github.com/sxyazi/yazi)                                                          | terminal file manager                                |
| [zathura-pdf-poppler](https://pwmt.org/projects/zathura/screenshots)                            | pdf viewer                                           |
| [zram-generator](https://github.com/systemd/zram-generator)                                     | a swap-ram alternative compressing ram               |
| [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)                         | zsh suggestions                                      |
| [zsh-fast-syntax-highlighting](https://github.com/zdharma/fast-syntax-highlighting)             | zsh syntax highlighting                              |

## Optional / Old Dependencies

| Pacman/AUR Dependencies                            | Description                      |
| :------------------------------------------------- | :------------------------------- |
| ghostscript                                        | required by mpv-pdf              |
| [xdo](https://github.com/baskerville/xdo)          | extra commands to manage windows |
| [xdotool](https://github.com/jordansissel/xdotool) | required for alt-tab using rofi  |
| [rofi](https://github.com/davatorium/rofi)         | menu launcher for GUIs and CLIs  |
| [rofimoji](https://github.com/fdw/rofimoji)        | emoji/icons picker               |
| xorg-xwininfo                                      | required by picom-trans          |
| xorg-xrdb                                          | for sxiv background              |

## archrice's neovim's configs automatically installs the following extensions when you open nvim

| Neovim Dependencies                                                                           | description                                                                  |
| :-------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------- |
| [cmp-buffer](https://github.com/hrsh7th/cmp-buffer)                                           | nvim-cmp source for buffer words                                             |
| [cmp-cmdline](https://github.com/hrsh7th/cmp-cmdline)                                         | nvim-cmp source for vim's cmdline                                            |
| [cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp)                                       | nvim-cmp source for neovim's built-in language server client                 |
| [cmp-path](https://github.com/hrsh7th/cmp-path)                                               | nvim-cmp source for filesystem paths.                                        |
| [codeium.nvim](https://github.com/Exafunction/codeium.vim)                                    | AI suggestions                                                               |
| [flash.nvim](https://github.com/folke/flash.nvim)                                             | navigate your code with search labels                                        |
| [friendly-snippets](https://github.com/rafamadriz/friendly-snippets)                          | snippets collection for a set of different programming languages             |
| [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)                                   | git decorations                                                              |
| [indent-blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim)               | adds indentation guides to all lines (including empty lines)                 |
| [lazy.nvim](https://github.com/folke/lazy.nvim)                                               | plugin manager                                                               |
| [mason.nvim](https://github.com/williamboman/mason.nvim)                                      | install and manage LSP servers, DAP servers, linters and formatters          |
| [mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim)                  | bridges mason.nvim with nvim-lspconfig                                       |
| [mason-null-ls.nvim](https://github.com/jay-babu/mason-null-ls.nvim)                          | bridges mason.nvim with null-ls                                              |
| [mini.nvim](https://github.com/echasnovski/mini.nvim)                                         | library of 40+ independent Lua modules                                       |
| [neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim)                               | file explorer                                                                |
| [none-ls.nvim](https://github.com/nvimtools/none-ls.nvim)                                     | inject LSP diagnostics, code actions and formatters                          |
| [nui.nvim](https://github.com/MunifTanjim/nui.nvim)                                           | UI Component Library                                                         |
| [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)                                               | a completion engine                                                          |
| [nvim-colorizer.lua](https://github.com/NvChad/nvim-colorizer.lua)                            | color highlighter (supports css, tailwind)                                   |
| [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)                                    | Configs for the Nvim LSP client                                              |
| [nvim-snippets](https://github.com/garymjr/nvim-snippets)                                     | native neovim snippet support for friendly-snippets and nvim-cmp             |
| [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)                         | syntax highlighting                                                          |
| [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) | Syntax aware text-objects, select, move, swap, and peek support              |
| [nvim-ts-autotag](https://github.com/windwp/nvim-ts-autotag)                                  | Use treesitter to **autoclose** and **autorename** html tag                  |
| [nvim-various-textobjs](https://github.com/chrisgrieser/nvim-various-textobjs)                | text objects based on regex                                                  |
| [plenary.nvim](https://github.com/nvim-lua/plenary.nvim)                                      | lua functions required by telescope                                          |
| [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)                            | extendable fuzzy finder over lists                                           |

## Modules used which are part of mini.nvim extension

| Module           | Description                              | Overview                                                                                 | Details                                                                                  |
| ---------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| mini.ai          | Extend and create `a`/`i` textobjects    | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-ai.md)          | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-ai.txt)          |
| mini.align       | Align text interactively                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-align.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-align.txt)       |
| mini.base16      | Base16 colorscheme creation              | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-base16.md)      | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-base16.txt)      |
| mini.bracketed   | Go forward/backward with square brackets | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-bracketed.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-bracketed.txt)   |
| mini.clue        | Show next key clues                      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-clue.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-clue.txt)        |
| mini.comment     | Comment lines                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-comment.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-comment.txt)     |
| mini.completion  | Completion and signature help            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-completion.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-completion.txt)  |
| mini.cursorword  | Autohighlight word under cursor          | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-cursorword.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-cursorword.txt)  |
| mini.files       | Navigate and manipulate file system      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-files.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-files.txt)       |
| mini.icons       | Icon provider                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-icons.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-icons.txt)       |
| mini.indentscope | Visualize and work with indent scope     | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-indentscope.md) | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-indentscope.txt) |
| mini.map         | Window with buffer text overview         | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-map.md)         | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-map.txt)         |
| mini.misc        | Miscellaneous functions                  | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-misc.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-misc.txt)        |
| mini.notify      | Show notifications                       | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-notify.md)      | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-notify.txt)      |
| mini.operators   | Text edit operators                      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-operators.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-operators.txt)   |
| mini.pairs       | Autopairs                                | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-pairs.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-pairs.txt)       |
| mini.splitjoin   | Split and join arguments                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-splitjoin.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-splitjoin.txt)   |
| mini.statusline  | Statusline                               | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-statusline.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-statusline.txt)  |
| mini.starter     | Start screen                             | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-starter.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-starter.txt)     |
| mini.surround    | Surround actions                         | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-surround.md)    | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-surround.txt)    |
| mini.tabline     | Tabline                                  | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-tabline.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-tabline.txt)     |
