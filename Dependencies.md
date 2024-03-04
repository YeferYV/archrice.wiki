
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
| [dragon-drop](https://github.com/mwh/dragon)                                                    | drag and drop file used in lf                        |
| [dunst](https://github.com/dunst-project/dunst)                                                 | notification manager                                 |
| efibootmgr                                                                                      | to change boot order                                 |
| exfat-utils                                                                                     | exfat file system support (for usb)                  |
| [eza](https://github.com/eza-community/eza)                                                     | show icons with ls                                   |
| festival-us                                                                                     | text to speech                                       |
| [fzf](https://github.com/junegunn/fzf)                                                          | fuzzy finder                                         |
| ghostscript                                                                                     | required by mpv-pdf                                  |
| gnome-keyring                                                                                   | required by some GUIs for sessions                   |
| grub                                                                                            | bootloader                                           |
| [imagemagick](https://github.com/ImageMagick/ImageMagick)                                       | for screenshots and pdf-to-image                     |
| [kanata-bin](https://github.com/jtroo/kanata)                                                   | keyboard layout                                      |
| [kitty](https://github.com/kovidgoyal/kitty)                                                    | graphics in the terminal                             |
| [lazygit](https://github.com/jesseduffield/lazygit)                                             | git UI in the terminal                               |
| [lf](https://github.com/gokcehan/lf)                                                            | terminal file manager                                |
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
| [networkmanager](https://wiki.archlinux.org/title/NetworkManager)                               | for managing wifi/ethernet                           |
| [noto-fonts](https://fonts.google.com/noto)                                                     | fonts for chrome and most GUIs                       |
| [noto-fonts-emoji](https://github.com/googlefonts/noto-emoji)                                   | emojis for chrome and most GUIs                      |
| ntfs-3g                                                                                         | ntfs file system support (for Windows10)             |
| perl-file-mimeinfo                                                                              | to open with `mimeopen` with chooser prompt          |
| [picom](https://github.com/yshui/picom)                                                         | for transparency/blur windows                        |
| pipewire-pulse                                                                                  | for audio                                            |
| [playerctl](https://github.com/altdesktop/playerctl)                                            | to control mpv/mpd/chrome-player                     |
| [polybar](https://github.com/polybar/polybar)                                                   | status bar                                           |
| [redshift](http://jonls.dk/redshift)                                                            | color temperature of screen                          |
| [ripgrep](https://github.com/BurntSushi/ripgrep)                                                | search text in files                                 |
| [rofi](https://github.com/davatorium/rofi)                                                      | menu launcher for GUIs and CLIs                      |
| [rofimoji](https://github.com/fdw/rofimoji)                                                     | emoji/icons picker                                   |
| [siji-git](https://github.com/stark/siji)                                                       | icons/fonts for polybar                              |
| [snapper](https://wiki.archlinux.org/title/Snapper)                                             | to make snapshots of btrfs file systems              |
| [starship](https://github.com/starship/starship/)                                               | shell prompt                                         |
| stow                                                                                            | to install dotfiles without symlinks repeated        |
| [sxhkd](https://github.com/baskerville/sxhkd)                                                   | to make window manager keymaps                       |
| [sxiv](https://github.com/xyb3rt/sxiv)                                                          | image viewer                                         |
| [ttf-3270-nerd](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/3270)         | retro font with icons (used in vscode terminal)      |
| [ttf-firacode-nerd](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/FiraCode) | ligatures fonts support with icons                   |
| [ttf-font-awesome](https://github.com/FortAwesome/Font-Awesome)                                 | font-awesome icons                                   |
| unclutter                                                                                       | to hide inactive cursor                              |
| [wezterm](https://github.com/wez/wezterm)                                                       | terminal emulator                                    |
| xclip                                                                                           | to copy/paste                                        |
| [xdo](https://github.com/baskerville/xdo)                                                       | to manage windows                                    |
| [xdotool](https://github.com/jordansissel/xdotool)                                              | fake keyboard/mouse input, window management         |
| xf86-input-synaptics                                                                            | touchpad with extended features                      |
| xorg-server                                                                                     | graphical server                                     |
| xorg-xinit                                                                                      | starts the graphical server                          |
| xorg-xsetroot                                                                                   | for cursor shape                                     |
| xorg-xwininfo                                                                                   | required by picom-trans                              |
| xwallpaper                                                                                      | to set wallpaper                                     |
| [yay](https://github.com/Jguer/yay)                                                             | to install [AUR](https://aur.archlinux.org) packages |
| [zathura-pdf-poppler](https://pwmt.org/projects/zathura/screenshots)                            | pdf viewer                                           |
| [zram-generator](https://github.com/systemd/zram-generator)                                     | a swap-ram alternative compressing ram               |
| [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)                         | zsh suggestions                                      |
| [zsh-fast-syntax-highlighting](https://github.com/zdharma/fast-syntax-highlighting)             | zsh syntax highlighting                              |

## archrice's neovim's configs automatically installs the following extensions when you open nvim

| Neovim Dependencies                                                                           | description                                                                     |
| :-------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| [aerial.nvim](https://github.com/stevearc/aerial.nvim)                                        | code outline window                                                             |
| [alpha-nvim](https://github.com/goolord/alpha-nvim)                                           | startup greeter                                                                 |
| [bufferline.nvim](https://github.com/akinsho/bufferline.nvim)                                 | buffer line                                                                     |
| [cmp-buffer](https://github.com/hrsh7th/cmp-buffer)                                           | nvim-cmp source for buffer words                                                |
| [cmp-cmdline](https://github.com/hrsh7th/cmp-cmdline)                                         | nvim-cmp source for vim's cmdline                                               |
| [cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp)                                       | nvim-cmp source for neovim's built-in language server client                    |
| [cmp-path](https://github.com/hrsh7th/cmp-path)                                               | nvim-cmp source for filesystem paths.                                           |
| [cmp_luasnip](https://github.com/saadparwaiz1/cmp_luasnip)                                    | luasnip completion source for nvim-cmp                                          |
| [codeium.nvim](https://github.com/Exafunction/codeium.vim)                                    | autocompletes your code with AI                                                 |
| [dressing.nvim](https://github.com/stevearc/dressing.nvim)                                    | improve the default vim.ui interfaces                                           |
| [flash.nvim](https://github.com/folke/flash.nvim)                                             | navigate your code with search labels                                           |
| [friendly-snippets](https://github.com/rafamadriz/friendly-snippets)                          | snippets collection for a set of different programming languages                |
| [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)                                   | git decorations                                                                 |
| [indent-blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim)               | adds indentation guides to all lines (including empty lines)                    |
| [lazy.nvim](https://github.com/folke/lazy.nvim)                                               | plugin manager                                                                  |
| [lspsaga.nvim](https://github.com/glepnir/lspsaga.nvim)                                       | floating UI for LSP                                                             |
| [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim)                                  | statusline                                                                      |
| [luasnip](https://github.com/L3MON4D3/LuaSnip)                                                | snippet engine                                                                  |
| [mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim)                  | bridges mason.nvim with nvim-lspconfig                                          |
| [mason-null-ls.nvim](https://github.com/jay-babu/mason-null-ls.nvim)                          | bridges mason.nvim with null-ls                                                 |
| [mason-nvim-dap.nvim](https://github.com/jay-babu/mason-nvim-dap.nvim)                        | bridges mason.nvim with nvim-dap                                                |
| [mason.nvim](https://github.com/williamboman/mason.nvim)                                      | install and manage LSP servers, DAP servers, linters and formatters             |
| [mini.nvim](https://github.com/echasnovski/mini.nvim)                                         | library of 30+ independent Lua modules                                          |
| [neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim)                               | file explorer                                                                   |
| [noice.nvim](https://github.com/folke/noice.nvim)                                             | replaces the UI for `messages`, `cmdline` and the `popupmenu`.                  |
| [none-ls.nvim](https://github.com/nvimtools/none-ls.nvim)                                     | inject LSP diagnostics, code actions and formatters                             |
| [nui.nvim](https://github.com/MunifTanjim/nui.nvim)                                           | UI Component Library                                                            |
| [nvim-autopairs](https://github.com/windwp/nvim-autopairs)                                    | autopairs braces                                                                |
| [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)                                               | a completion engine                                                             |
| [nvim-colorizer.lua](https://github.com/NvChad/nvim-colorizer.lua)                            | color highlighter (supports css, tailwind)                                      |
| [nvim-dap](https://github.com/mfussenegger/nvim-dap)                                          | Debug Adapter Protocol client                                                   |
| [nvim-dap-ui](https://github.com/rcarriga/nvim-dap-ui)                                        | A UI for nvim-dap                                                               |
| [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)                                    | Configs for the Nvim LSP client                                                 |
| [nvim-material-icon-v3](https://github.com/Allianaab2m/nvim-material-icon-v3)                 | material icons for neotree/bufferline/statusbar                                 |
| [nvim-neoclip.lua](https://github.com/AckslD/nvim-neoclip.lua)                                | Clipboard manager with telescope integration                                    |
| [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)                         | syntax highlighting                                                             |
| [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) | Syntax aware text-objects, select, move, swap, and peek support                 |
| [nvim-ts-autotag](https://github.com/windwp/nvim-ts-autotag)                                  | Use treesitter to **autoclose** and **autorename** html tag                     |
| [nvim-ufo](https://github.com/kevinhwang91/nvim-ufo)                                          | folding with treesitter and lsp aware                                           |
| [nvim-various-textobjs](https://github.com/chrisgrieser/nvim-various-textobjs)                | text objects based on regex                                                     |
| [nvim-web-devicons](https://github.com/nvim-tree/nvim-web-devicons)                           | icons with colors required by neotree/bufferline                                |
| [plenary.nvim](https://github.com/nvim-lua/plenary.nvim)                                      | lua functions required by telescope                                             |
| [poimandres.nvim](https://github.com/olivercederborg/poimandres.nvim)                         | colorscheme                                                                     |
| [project.nvim](https://github.com/ahmedkhalf/project.nvim)                                    | project management with telescope support                                       |
| [promise-async](https://github.com/kevinhwang91/promise-async)                                | port Promise Async from JavaScript to Lua, required by nvim-ufo                 |
| [SchemaStore.nvim](https://github.com/b0o/SchemaStore.nvim)                                   | access to the [SchemaStore](https://github.com/SchemaStore/schemastore) catalog |
| [scope.nvim](https://github.com/tiagovla/scope.nvim)                                          | scopes buffers to tabs cleaning up tabline plugins like                         |
| [smart-splits.nvim](https://github.com/mrjones2014/smart-splits.nvim)                         | intuitive split pane management that uses a mental model of left/right/up/down  |
| [statuscol.nvim](https://github.com/luukvbaal/statuscol.nvim)                                 | configurable 'statuscolumn' and click handlers                                  |
| [tailwindcss-colorizer-cmp.nvim](https://github.com/roobert/tailwindcss-colorizer-cmp.nvim)   | add vs-code-style TailwindCSS color hints to the `nvim-cmp` completion menu.    |
| [telescope-file-browser.nvim](https://github.com/nvim-telescope/telescope-file-browser.nvim)  | file browser extension for telescope.nvim                                       |
| [telescope-fzf-native.nvim](https://github.com/nvim-telescope/telescope-fzf-native.nvim)      | fzf extension for telescope.nvim                                                |
| [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)                            | extendable fuzzy finder over lists                                              |
| [textobj-word-column.vim](https://github.com/coderifous/textobj-word-column.vim)              | word-based column text-object                                                   |
| [toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim)                                 | manage multiple terminal windows                                                |
| [tokyonight.nvim](https://github.com/folke/tokyonight.nvim)                                   | colorcheme                                                                      |
| [vim-columnmove](https://github.com/machakann/vim-columnmove)                                 | implements several keymappings to move cursor in vertical direction             |
| [vim-illuminate](https://github.com/RRethy/vim-illuminate)                                    | highlights word under the cursor using either LSP, Tree-sitter or regex         |
| [vim-textobj-user](https://github.com/kana/vim-textobj-user)                                  | plugin to create text objects, required by textobj-word-column.vim              |
| [vim-visual-multi](https://github.com/mg979/vim-visual-multi)                                 | multiple virtual cursors                                                        |
| [which-key.nvim](https://github.com/folke/which-key.nvim)                                     | displays a popup with possible keybindings                                      |



## Modules used which are part of mini.nvim extension

| mini.nvim Modules used | Description                              | Overview                              | Details                               |
| ---------------------- | ---------------------------------------- | ------------------------------------- | ------------------------------------- |
| mini.ai                | Extend and create `a`/`i` textobjects    | [README](readmes/mini-ai.md)          | [Help file](doc/mini-ai.txt)          |
| mini.align             | Align text interactively                 | [README](readmes/mini-align.md)       | [Help file](doc/mini-align.txt)       |
| mini.bracketed         | Go forward/backward with square brackets | [README](readmes/mini-bracketed.md)   | [Help file](doc/mini-bracketed.txt)   |
| mini.comment           | Comment lines                            | [README](readmes/mini-comment.md)     | [Help file](doc/mini-comment.txt)     |
| mini.files             | Navigate and manipulate file system      | [README](readmes/mini-files.md)       | [Help file](doc/mini-files.txt)       |
| mini.indentscope       | Visualize and work with indent scope     | [README](readmes/mini-indentscope.md) | [Help file](doc/mini-indentscope.txt) |
| mini.map               | Window with buffer text overview         | [README](readmes/mini-map.md)         | [Help file](doc/mini-map.txt)         |
| mini.operators         | Text edit operators                      | [README](readmes/mini-operators.md)   | [Help file](doc/mini-operators.txt)   |
| mini.sessions          | Session management                       | [README](readmes/mini-sessions.md)    | [Help file](doc/mini-sessions.txt)    |
| mini.splitjoin         | Split and join arguments                 | [README](readmes/mini-splitjoin.md)   | [Help file](doc/mini-splitjoin.txt)   |
| mini.surround          | Surround actions                         | [README](readmes/mini-surround.md)    | [Help file](doc/mini-surround.txt)    |
| mini.trailspace        | Trailspace (highlight and remove)        | [README](readmes/mini-trailspace.md)  | [Help file](doc/mini-trailspace.txt)  |
