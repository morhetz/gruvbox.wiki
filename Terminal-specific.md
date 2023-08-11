If you're using GUI version of vim that should be enough. Otherwise let me guide you through the hell of terminal specific issues.

First of all you should check this screenshot, as how it **shouldn't** look:
![Screenshot](https://camo.githubusercontent.com/26c7f6f2495059d00675afe881d2e4709f0801ad/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f323331343037342f313236323431302f37326165323337362d326333652d313165332d383330622d3063363235376434656462362e706e67)

### Issues
#### 1. Italics is disabled
Most terminals don't handle italics right so gruvbox disables italics for terminals by default. But if you're using urxvt or gnome-terminal you should try setting `let g:gruvbox_italic=1` *before* `colorscheme gruvbox` to enforce displaying italics

#### 2. Colors are off
By default gruvbox will act as usual 256-color theme, but colors wouldn't be that vivid due to limitations of 256-palette. Compare the **wrong** screenshot above with README preview or any from the [Gallery](https://github.com/morhetz/gruvbox/wiki/Gallery). The difference isn't edgy, but pretty visible enough (changes in red color and shades of gray should be most noticeable). You could run vim in terminal and GUI version side by side.

There are four possible ways to get right colors at the terminal:
- using neovim/recent vim
- using 256-color gruvbox palette shellscript
- using terminal 16-color base colorscheme
- using urxvt-256-xresources

##### 0. (Recommended) Neovim/Vim True Color support

Neovim and recent Vim support true color terminal out of the box with just a single configuration option. No workarounds anymore. Just add
```vim
"Use 24-bit (true-color) mode in Vim/Neovim when outside tmux.
"If you're using tmux version 2.2 or later, you can remove the outermost $TMUX check and use tmux's 24-bit color support
"(see < http://sunaku.github.io/tmux-24bit-color.html#usage > for more information.)
if (empty($TMUX) && getenv('TERM_PROGRAM') != 'Apple_Terminal')
  if (has("nvim"))
    "For Neovim 0.1.3 and 0.1.4 < https://github.com/neovim/neovim/pull/2198 >
    let $NVIM_TUI_ENABLE_TRUE_COLOR=1
  endif
  "For Neovim > 0.1.5 and Vim > patch 7.4.1799 < https://github.com/vim/vim/commit/61be73bb0f965a895bfb064ea3e55476ac175162 >
  "Based on Vim patch 7.4.1770 (`guicolors` option) < https://github.com/vim/vim/commit/8a633e3427b47286869aa4b96f2bfc1fe65b25cd >
  " < https://github.com/neovim/neovim/wiki/Following-HEAD#20160511 >
  if (has("termguicolors"))
    set termguicolors
  endif
endif
``` 
to your Vim/Neovim configuration file to allow it to support Truecolor, which is usually your `~/.vimrc` or your `~/.config/nvim/init.vim`. Also see [this repo](https://github.com/termstandard/colors#terminal-emulators) for a list of supported terminals. These older, related sources might still be useful (note that Neovim previously used an environment variable instead of a configuration option to enable True Color support):

[Neovim + iTerm2 + Truecolor = Awesome](https://medium.com/@ericclifford/neovim-item2-truecolor-awesome-70b975516849)

[True colour (24 bit) with Neovim, tmux and iTerm2](https://chris.chowie.net/2015/04/19/True-colour-with-neovim-tmux-and-iterm2/)

[Neovim Gets True Color Support in the Terminal](https://www.reddit.com/r/vim/comments/2zpqg2/neovim_gets_true_color_support_in_the_terminal/)

##### a. 256-color gruvbox palette shellscript
Gruvbox contains shellscript ([default](https://github.com/morhetz/gruvbox/blob/master/gruvbox_256palette.sh) and [osx-iterm2](https://github.com/morhetz/gruvbox/blob/master/gruvbox_256palette_osx.sh) versions), which would overload system default 256-color palette with precise gruvbox colors. Try running terminal vim before and after executing this script to feel the difference. To avoid the necessity of reexecuting it each time you're opening terminal, you should start this script from .bashrc//.zshrc//.profile either like this:
```
source "$HOME/.vim/bundle/gruvbox/gruvbox_256palette.sh"
```
or, using version for **old iTerm2 < 2.9** (modern iTerm builds are compatible with `no-osx` script):
```
source "$HOME/.vim/bundle/gruvbox/gruvbox_256palette_osx.sh"
```
where `$HOME/.vim/bundle/` is your preferred plugin manager bundles installation path

**Edit**: Doesn't work at Konsole, see [issue #35](https://github.com/morhetz/gruvbox/issues/35).

##### b. terminal 16-color base colorscheme

This is a loose solution as you should set gruvbox as your terminal colorscheme and only 10 main colors of the whole gruvbox palette would be overloaded. But in the case of troubles with gruvbox-shellscript this is the only way to get precise colors at the terminal. First of all, let's define `g:gruvbox_termcolors` option at your .vimrc:
```
let g:gruvbox_termcolors=16
```
This way gruvbox would pick base colors right from your terminal colorscheme. Refer [color.table](https://github.com/morhetz/gruvbox-generalized/blob/master/color.table) for gruvbox ↔ termcolors correlation.
Next thing you'd need is gruvbox terminal colorscheme. You could pick both dark and light Xresources versions from [gruvbox-generalized](https://github.com/morhetz/gruvbox-generalized/tree/master/xresources) repo. iTerm2 colorschemes are also [there](https://github.com/morhetz/gruvbox-generalized/tree/master/iterm2).

##### c. urxvt-256-xresources

If you're on Arch Linux and using [urxvt-256-xresources](https://aur.archlinux.org/packages/rxvt-unicode-256xresources) you could try setting 256-color gruvbox palette at your Xresources same way as it's provided at [gruvbox-generalized](https://github.com/morhetz/gruvbox-generalized) repo. Take a look at [gruvbox-urxvt256.xresources](https://github.com/morhetz/gruvbox-generalized/blob/master/urxvt256/gruvbox-urxvt256.xresources) for details. This should do the same thing as gruvbox 256-color palette shellscript, but the result would be fixed to urxvt only.

### Troubleshooting
#### 1. Effect of gruvbox_256palette.sh gets reset on Alt-Tab

That's known issue with Ubuntu GTK-themes and//or VTE-based terminals. Refer [†][1] for more details. Known affected terms are Gnome Terminal, Terminator and Lilyterm and probably more VTE-based. Though, with Lilyterm option 'Dim text when inactive' set off, everything works fine. There is **no** known solution//workaround to fix this. If you're disappointed with such behavior, please report issues to terminal developers, there no thing I can currently do with that.

   [1]: https://github.com/morhetz/gruvbox/issues/13#issuecomment-30063099