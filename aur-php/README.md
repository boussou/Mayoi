# The mayoi-php AUR package

[PKGBUILD](PKGBUILD) is a meta-package for PHP language support in Mayoi,
with nothing to build: it pulls in [`phpactor`](https://aur.archlinux.org/packages/phpactor),
the language server Mayoi's bundled PHP plugin (`plugins/php`) runs over
stdio, and the `php` it runs on. The plugin itself is embedded in the
`mayoi` package at build time, so this package only gathers the
dependencies; its lower bound on `mayoi` is the release that carries
`plugins/php`.

The plugin starts off: turn it on in Mayoi's **Plugins** page of the
settings window, or from the **Turn On** a PHP file offers. Its `path`
setting names phpactor when it is not on the path.

## Build, check and submit

```sh
makepkg --printsrcinfo > .SRCINFO   # after changing the PKGBUILD
makepkg -si                          # builds and installs the meta-package
```

Submit it as its own AUR repository, `mayoi-php`, the way `aur/` is `mayoi`'s.
