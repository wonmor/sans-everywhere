# Sans Everywhere

One command to use the Google Sans font across a Linux desktop, and one to put everything back.

    git clone https://github.com/wonmor/sans-everywhere
    cd sans-everywhere
    ./sans-everywhere on

| Command | Does |
|---|---|
| `on` | Downloads Google Sans and Google Sans Code from Google Fonts and makes them the default sans and monospace fonts |
| `on --replace` | Also swaps in for common fonts that apps ask for by name, such as Ubuntu, Cantarell, Roboto and Arial |
| `off` | Restores your previous fonts and removes what it added |
| `status` | Shows which fonts are in use |

It changes only your own account: a fontconfig rule, the GNOME font settings (keeping your sizes) and, if you
use Flatpak, permission for those apps to read the rule.

## Good to know

- Tested on Ubuntu 26.04 with GNOME. The default-font rule should work on other desktops, but a font chosen in
  their own settings wins.
- Google Sans has no Korean, Chinese or Japanese letters, so that text keeps your existing font.
- Apps that bring their own fonts, and some Snap apps, will not change.
- `--replace` can shift layouts in documents that use Arial or Helvetica.

## Licence and trademarks

The script is MIT licensed. The fonts are not included here. They are downloaded from
[Google Fonts](https://github.com/google/fonts) under the
[SIL Open Font License 1.1](https://openfontlicense.org), and the licence text is saved next to them.

Google and Google Sans are trademarks of Google LLC. This project is not affiliated with or endorsed by Google.
