# phinger-cursors-colors

Phinger Cursors in 11 strong colors.

![Preview of the 11 color themes](preview.png)

## Credit

This project is based on [Phinger Cursors](https://github.com/phisch/phinger-cursors) by **phisch**. The cursor design is phisch's work. This project changes the colors.

## Install

These commands are for GNOME. In a terminal, inside this project's folder:

```bash
mkdir -p ~/.local/share/icons
cp -a themes/. ~/.local/share/icons/
gsettings set org.gnome.desktop.interface cursor-theme phinger-cursors-pink
```

For a different color, replace `pink` with its name, as listed in the `themes` folder.

To go back to your system's standard cursor:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

## You may also like

These are GNOME extensions (small add-ons) made by other people. Both list GNOME 50 as supported.

### Cursor Ink

[Cursor Ink](https://github.com/michaelknap/cursor-ink) shows a spreading circle when you click, so people watching can see where you clicked. It also has a ring that follows the pointer.

```bash
cd "$(mktemp -d)"
git clone https://github.com/michaelknap/cursor-ink
./cursor-ink/install.sh
```

Log out, log in again, then turn it on:

```bash
gnome-extensions enable cursor-ink@mknap.com
```

To keep the click circle and turn off the ring, run:

```bash
gsettings --schemadir ~/.local/share/gnome-shell/extensions/cursor-ink@mknap.com/schemas set org.gnome.shell.extensions.cursor-ink show-ring false
```

## License

[CC BY-SA 4.0](LICENSE), the same license as the original. You may share and change these cursors if you give credit, say what you changed, and use the same license.
