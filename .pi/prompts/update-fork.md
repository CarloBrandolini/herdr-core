---
description: Update the patched herdr-core Arch package to the latest stable release
---

Work in this checkout. Read AGENTS.md and arch/README.md. Never restart or
stop the user's core, run just install, or answer trust or sudo prompts.

1. Require a clean tree. Verify upstream is herdrdev/herdr-core and origin
   is my fork before any network operation. Respect repository trust checks.
   Compare the stable version at https://releases.herdr.dev/core/latest.json,
   pacman -Si omarchy/herdr-core, arch/PKGBUILD and the installed package.
   If a tag cannot be fetched or verified, stop and explain. Never use an
   unreleased branch tip, invent a tag or downgrade.
2. Review upstream changes and the fork diff (`stable..patched`). For a new
   release, fetch the exact stable tag from upstream, require a fast-forward
   from `stable`, and merge it into a new update branch based on patched. Update
   pinned submodules after review. Resolve straightforward conflicts; ask
   about behavior changes. For an Omarchy-only rebuild review packaging
   changes instead. If current, report that and stop.
3. Preserve Ctrl+Z via attach --suspend-key ctrl+z (exit 20, program survives),
   normal detach and stock behavior without the option. Remove redundant
   patches if upstream now implements the same contract. Update pkgver,
   pkgrel and toolchain pins as needed. Do not publish upstream release tags.
4. Run just check in isolated test paths, build with makepkg and verify the
   package contents, version, provides and suspend behavior. Run agent-wrap
   tests with the extracted binary bound over /usr/bin/herdr-core only in
   bubblewrap (tests reset PATH). Do not advance branches on failures.
5. Present the diff summary and exact pacman -U command for my approval.
   Let me handle authentication and package conflict confirmation. Verify
   the installed package and hc attach --help. Then commit the remaining
   changes, fast-forward `stable` to the verified tag and `patched` to the
   tested branch, then switch to `patched`. Leave the push to me. Report
   versions, checks, commits and the command to push `stable` and `patched`.
