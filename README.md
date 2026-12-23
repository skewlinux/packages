# Skew Linux packages

Storage for Skew Linux `.deb` packages. This repository holds no source code:
each GitHub Release here is one package version, tagged `<package>-<version>`
(for example `skew-compositor-1.0.1`), with the `.deb` files for each
architecture attached.

You don't download from here directly. The Skew APT mirror (skewlinux/skew-mirror)
indexes these releases, serves signed package lists and redirects downloads here.
APT checks every file against the signed hashes.

Rules for publishers (enforced by the package workflow in skewlinux/skew):

- A published version is never replaced. A fix is a higher version and a new release,
  because clients that already saw the old hash would reject a changed file.
- Tags can't contain `:`, so Skew packages don't use Debian version epochs.
- This repository must stay public so APT can download anonymously.
