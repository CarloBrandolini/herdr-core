# Personal Arch build

`master` tracks upstream development. `stable` points to the last
integrated upstream release tag. `patched` adds
the attach suspension patch and packaging. Run Pi's `/update-fork` from
the root of the trusted patched checkout to review an update.

Build **from this checkout**, not a standalone copy of the PKGBUILD.
Initialize the pinned vendor/ghostty submodule first. Requires base-devel,
mise, Rust 1.95.0 and Zig 0.16.0. With a clean patched tree:

```sh
cd arch
makepkg -cf
sudo pacman -U "$(makepkg --packagelist)"
```

Check the proposed replacement of herdr-core (not herdr-app). The package
owns both /usr/bin/herdr-core and the hc symlink. Verify with
`pacman -Qo /usr/bin/hc` and `hc attach --help`. Installation does not
restart the running core. Don't use hc update or just install.

Use upstream's version for pkgver. For the matching Omarchy pkgrel N,
use N.1, N.2, ... for local builds. Start at 1.1 if ahead of Omarchy.
This lets the post-update hook distinguish local builds from an Omarchy
rebuild (e.g. 2 > 1.1). If herdr-app requires a newer core, update this
package first; don't bypass dependency checks.

## Testing on a machine with hc installed

The upstream distribution and machine tests expect no system hc. Mask
/usr/bin/herdr-core (also the target of /usr/bin/hc) **only inside the
test namespace**, and put system Python before mise shims for exec tests.
Run from the root with bubblewrap and the upstream check tools installed:

```sh
(
  scratch=$(mktemp -d /var/tmp/hc-check.XXXXXXXX) || exit 1
  trap 'rm -rf "$scratch"' EXIT
  unset HC_SOCKET HC_TERMINAL_ID
  export HC_SESSION=check XDG_RUNTIME_DIR="$scratch/run"
  export XDG_STATE_HOME="$scratch/state" XDG_CONFIG_HOME="$scratch/config"
  mkdir -m700 "$scratch/run" "$scratch/state" "$scratch/config"
  touch "$scratch/mask"
  mise exec rust@1.95.0 zig@0.16.0 -- bwrap --bind / / --dev /dev \
    --ro-bind "$scratch/mask" /usr/bin/herdr-core -- sh -c 'PATH=/usr/bin:$PATH just check'
)
```

To return to stock, install `omarchy/herdr-core` with pacman -S and
confirm removal of herdr-core-kerl. The update hook skips absent forks.
