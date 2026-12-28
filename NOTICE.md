# NOTICE — IPY & AWAK Shell

IPY & AWAK Shell is a **fork** of
[gentle-shell-gpui](https://github.com/Gentleman-Programming/gentle-shell-gpui),
a native Rust + GPUI desktop workspace for AI coding agents, distributed under
the MIT License. It is **based on** that project; it is not the upstream
project, and nothing here implies sponsorship, endorsement or official status.

## License and attribution

- The upstream code keeps its MIT License: upstream ships its own `LICENSE`
  (MIT, `Copyright (c) 2026 Gentleman Programming and the Gentle Shell GPUI
  contributors`), and this fork's `LICENSE` reproduces that copyright line and
  the MIT text verbatim.
- The fork's modifications and additions are **closed**: `Copyright (c) 2026
  IPY & AWAK. All rights reserved.`, declared in the "About this fork" section
  of `LICENSE`, and **not** covered by the MIT license.
- This fork's source repository is **private**. The public face is
  [`ShansMorrette/ipy-awak-releases`](https://github.com/ShansMorrette/ipy-awak-releases),
  which publishes the releases and the files the licenses ask for: `LICENSE`,
  this `NOTICE.md` and `THIRD-PARTY-NOTICES.md`.
- Upstream authorship is recorded in `CREDITS.md` (generated from the git
  history by `scripts/credits.sh`, shown in Configuration › About). It is kept
  as the attribution surface it is.

## Trademarks

The upstream trademark policy is the governing notice. Its current wording
([TRADEMARKS.md](https://github.com/Gentleman-Programming/gentle-shell/blob/main/TRADEMARKS.md)):

> **Covered marks** — **Alan Buscaglia** owns the **gentle-shell** and
> **gentle-pi** trademarks when they are used as project or package
> identifiers, together with their associated logos. This policy does not claim
> ownership of any third-party **Pi** names or marks.
>
> **Permitted references** — You may make truthful, nominative references to
> gentle-shell and gentle-pi, link to the official project, and make factual
> statements that a product is based on or compatible with gentle-shell or
> gentle-pi. These references must not be misleading or imply a relationship
> that does not exist.
>
> **Forks and modified distributions** — Modified distributions and forks must
> use distinct primary names and branding. They may truthfully state that they
> are based on or compatible with gentle-shell or gentle-pi, provided that the
> statement does not imply that the distribution is official, sponsored,
> endorsed, certified, or partnered.

The policy requires modified distributions and forks to use **distinct primary
names and branding**. This fork complies:

| Surface | Upstream | This fork |
| --- | --- | --- |
| Product display name | Gentle Shell | **IPY & AWAK Shell** |
| Slug / binary / crate / data dir | `gentle-shell-gpui` | `ipy-awak-shell` |
| Headless server binary | `gentle-shell-server` | `ipy-awak-shell-server` |
| macOS bundle id | `io.github.ismaelosuna7824.gentle-shell-gpui` | `com.ipy-awak.shell` |
| GPUI app id / `.desktop` `StartupWMClass` | `dev.gentle-shell.gpui` | `com.ipy-awak.shell` |
| Windows installer AppId | `{EA8317C7-3FC6-4F38-B4D6-C32357A71260}` | kept as upstream's, for upgrade continuity (not a visible brand surface) |
| Windows `AppPublisher` | `Ismael Osuna` | IPY & AWAK |
| Icons, installer art, banner art | the "rose" / pixel wordmark | our own art in `packaging/icons/source` |

The upstream "rose" art is dropped: the braille `ROSE`/`ROSE_SHADE` map, the
pixel `TEXT_LOGO` wordmark, `packaging/icons/icon.svg` and every icon generated
from them were regenerated from our own source art by
`packaging/icons/generate.sh`. The one remaining upstream-drawn icon,
`crates/app/src/platform/desktop_entry/icon-v1.png`, is never displayed: it only
identifies an icon file written by an upstream release so a launcher entry can
be replaced.

## Names this fork keeps, on purpose

These are the names of **other** upstream products this app drives or credits.
They are factual dependency names, not our branding, and are not renamed:
`gentle-shell` (the backend CLI this app launches), `gentle-pi`, `gentle-ai`,
its managed install paths, Engram, `gentle-stream`, Maestro, the
`gentle-design` / `gentle-ui` / `gentle-browser` / `gentle-device` /
`gentle-screen` / `gentle-open` tools, `pi.dev`, the `pi-rpc` crate and the
upstream documentation, release and Discord links.

## Distribution

The source repository of this fork is private and its modifications are closed
(all rights reserved); the upstream code stays under the MIT license above.
Releases, installers, the in-app updater and the `SHA256SUMS` file for this
fork are published from the public
[`ShansMorrette/ipy-awak-releases`](https://github.com/ShansMorrette/ipy-awak-releases)
repository — never from the upstream one — together with `LICENSE`, this
`NOTICE.md` and `THIRD-PARTY-NOTICES.md`.
