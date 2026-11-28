# st-community

A build of the [Suckless Simple Terminal](https://st.suckless.org) (st) with many essential community patches modified to work together.
Targets st revision `fdaadd5` (a few fix commits after st version `0.9.3`), and most likely wont work with other versions without manual changes to the patches.

A single unified git patch file with all patches built-in is included as a github releases.
You can apply directly to the st source, as explained below.
If you use Arch Linux, a package is available in the [AUR](https://aur.archlinux.org/packages/st-community-git).
Individual patches used to create it are provided in the `patches/` directory.

![Example image](assets/example.png)

## Patches included

- [alpha](https://st.suckless.org/patches/alpha/) _(also applied to the osc 11 background)_
- [boxdraw](https://st.suckless.org/patches/boxdraw/) _(enabled by default, except braile)_
- [scrollback](https://st.suckless.org/patches/scrollback/) _(with reflow, mouse, altscreen & mouse increment subpatches, modified to work with boxdraw)_
- [ligatures](https://st.suckless.org/patches/ligatures/) _(0.9.3 boxdraw version)_
- [xresources](https://st.suckless.org/patches/xresources-with-reload-signal/) _(live reload with USR1, modified to also read alpha value)_
- [clipboard](https://st.suckless.org/patches/clipboard/)
- [desktopentry](https://st.suckless.org/patches/desktopentry/)
- [sync](https://st.suckless.org/patches/sync/) _(modified for st 0.9)_
- [copyurl](https://st.suckless.org/patches/copyurl/) _(with multiline)_
- [undercurl](https://st.suckless.org/patches/undercurl/) _(modified to work with previous patches)_
- [openclipboard](https://st.suckless.org/patches/open_copied_url/) _(modified to work with previous patches)_
- [netwmicon](https://st.suckless.org/patches/netwmicon/) _(modified to work with previous patches)_
- [glyph wide support](https://st.suckless.org/patches/glyph_wide_support/) _(rewritten to work with ligatures, also fixes cut off italics, wide glyphs only overflow into blank cells)_

## Using this build

Download the generated unified patch file from the github releases tab, then clone the st source and apply it by running:
```sh
git clone https://git.suckless.org/st st
cd st
git checkout fdaadd5
git apply path/to/st-community-xxx-xxx.diff
```
Alternatively, use the provided `patch.sh` script to automatically download the correct revision and apply the patch.
Note that git apply is required, as the normal patch command cannot handle binary files.
Then, compile st and install it directly from downloaded `st` directory by running:
```
make
make install # Requires root
```
Compiling may require installing the necessary libraries into your system.

## Configuration

St's main configuration method is by changing hard-coded values in `config.def.h`, and then recompiling the software.
You may do this by manually modifying the source, or by changing `patches/99-config.diff` and reapplying it.

Thanks to the `xresources` patch some values (like colors and font) can be read from the X resources database (usually stored at `~/.Xresources`) on the fly.
St will detect any of the following variables if used:

```css
st.colorX            /* Where X is a number in the range [0, 15] */
st.foreground
st.background
st.cursorColor
st.reverse-cursor
st.alpha
st.font
st.termname
st.blinktimeout
st.bellvolume
st.borderpx
st.cursorshape
st.csscale
st.shscale
```

When specifying variables like this, they override compile-time configuration.
Remember to run `xrdb -merge ~/.Xresources` after modifying the file, for changes to take effect.
If you have terminal instances already running, you can send them a `USR1` signal to make st hot-reload changes, using something like `kill -USR1 $(pidof st)`.

For example, your `.Xresources` file may look like:

```css
! St specific config
st.font: Iosevka Nerd Font Mono:style=Regular:pixelsize=14:antialias=true:autohint=false
st.borderpx: 6
st.alpha: 1.0

! Global config
*.foreground:  #dcdcdc
*.background:  #121212
*.cursorColor: #dcdcdc

! Black
*.color0:      #1e2132
*.color8:      #6b7089

! Red
*.color1:      #e27878
*.color9:      #e98989

! Green
*.color2:      #b4be82
*.color10:     #c0ca8e

! Yellow
*.color3:      #e2a478
*.color11:     #e9b189

! Blue
*.color4:      #84a0c6
*.color12:     #91acd1

! Magenta
*.color5:      #a093c7
*.color13:     #ada0d3

! Cyan
*.color6:      #89b8c2
*.color14:     #95c4ce

! White
*.color7:      #c6c8d1
*.color15:     #d2d4de
```

## Included keybinds

The patch ships with the following keybinds by default:

- Mouse `Button4` and `Button5` for scrolling.
- Mouse `Button2` to paste selection.
- `Control Shift C` and `Control Shif V` for copy-pasting.
- `Control Shift Y` or `Shift Insert` to paste selection.
- `Control Shift Prior`, `Control Shift Next` and `Control Shift Home` to zoom in, out and reset zoom, respectively.
- `Meta l` and `Meta o` to scroll through visible URLs and open them, respectively.

## Undercurl

This build includes the undercurl patch, which enables st to show a curly line underneath errors if your editor supports it.
If you wish to use it, you must install the modified terminfo entry for st in your home directory by running:
```sh
tic -sx st.info
```
in the patched st source directly.

## Glyph overflow

Stock st cuts off anything a glyph draws outside its cells when the text style changes, such as the slanted top of italic letters (an italic `d` looks like an `a`).
It also clips symbols that some fonts draw wider than their cell, for example `●`, `✓` or `→` in Iosevka (including its Nerd Font Mono variant).
This build lets glyphs overhang into their neighbouring cells, so italics are drawn whole.
Wide symbols, the ones reaching more than half a cell past their own, only overflow into the next cell if it is blank, like WezTerm does by default.
Otherwise they are clipped to their own cell, instead of overlapping the next character. Ligatures are not affected.
To have these symbols always fit in a single cell, use a font variant designed for terminals, such as Iosevka Term.

## Modifying

Add or remove any patch files from the `patches/` directory.
Then, use the `generate.sh` script to download the st source and apply all patches in the `patches/` directory in order.
You now have a patched version of st in the `st/` directory.
This will also create a new unified patch with your changes included, which you can use separately if you wish.

# Credits

Most of the included patches have been modified to apply together without any interaction needed.
All files included are credited to their respective authors, see each file for more information.
Based on suckless.org's [Suckless Simple Terminal](https://st.suckless.org/).
