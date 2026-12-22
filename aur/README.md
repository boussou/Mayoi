# The AUR package

[PKGBUILD](PKGBUILD) builds Mayoi from its source at the `v<version>` tag,
the way [`mygo build`](https://github.com/egoist/mygo) builds the official
releases, less the update feed flags: a package updates with pacman, not the
app's own updater. The AUR also carries
[`mayoi-bin`](https://aur.archlinux.org/packages/mayoi-bin), an orphaned
package of the official binary tarballs; this `mayoi` package builds from
source instead.

## Build and install

```sh
makepkg -si    # builds mayoi-<version>-1-<arch>.pkg.tar.zst and installs it
```

The build needs `go` and `jq`, and downloads the module cache and
`libghostty-vt` — the terminal's emulator library, from the mygo release the
`mygo` version `go.mod` pins. Set `GOCACHE` and `GOMODCACHE` in the
environment to build against caches of your own instead of the package's.

## Bump for a new release

After [`scripts/bump.sh`](../scripts/bump.sh) has tagged a release:

1. Set `pkgver` in `PKGBUILD` to the new version.
2. `updpkgsums` — refreshes the tag archive's checksum.
3. Check `libghostty-vt`'s sums: in the `mygo` version `go.mod` pins, read
   `plugins/terminal/mygo-plugin.json` (in the module cache, or on GitHub)
   and update `source_x86_64`/`source_aarch64` and their sums if the library
   release changed.
4. If `mygo.json`'s `linux` section, name or file associations changed, sync
   the desktop file in `package()` with what `mygo build` would write.
5. `makepkg --printsrcinfo > .SRCINFO`, then commit and push both files to
   the AUR repository (see below).

## Submit to the AUR

The package base `mayoi` does not exist in the AUR yet. With an
[aur.archlinux.org](https://aur.archlinux.org) account:

```sh
cd aur
git init && git add PKGBUILD .SRCINFO mayoi.install
git commit -m "mayoi 0.23.12-1"
git remote add aur ssh://aur@aur.archlinux.org/mayoi.git
git push aur master
```

Set the `# Maintainer` line of `PKGBUILD` to your name and the email of your
AUR account first. For `mayoi-bin`, which is orphaned, submitting an update
to it makes you its maintainer; see the [AUR](https://aur.archlinux.org) for
the exact flow your account offers.