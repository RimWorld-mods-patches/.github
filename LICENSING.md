# Licensing policy

These rules apply to every repository in the RimWorld-mods-patches GitHub organization. Each
repository applies them in its own `LICENSE`, `NOTICE` and file headers. This is a working policy,
not legal advice.

## Copyright holders

A GitHub organization is not a legal person and cannot hold copyright. Copyright lines name people
by their legal names:

- Aleksei Nikitin (GitHub `M-r-A`)
- Roman Golovin (GitHub `romangr`, commits as `roman_gr`)

A handle may follow a name in parentheses, but never stands alone. License and notice files carry
no email addresses.

Both names go on a repository only where both wrote part of it, or where the author of the rest
agreed to share the line; Roman Golovin confirms this per repository. Other contributors keep the
copyright in what they wrote; naming them as holders, or relicensing their code, needs their
agreement.

## Our own repositories

New repositories use the Apache License 2.0. Repositories that chose another license keep it.

| Repository | License | Copyright line lives in |
|---|---|---|
| rimworld-livetests | Apache-2.0 | `NOTICE` |
| realistic-bases | Apache-2.0 | `NOTICE` |
| remote-doors | Apache-2.0 | `NOTICE` |
| rimapi-debug-actions | MIT | `LICENSE` |
| rimworld-dev-skills | MIT (it is vendored into both MIT and Apache-2.0 repositories) | `LICENSE` |

Apache-2.0 repositories:

- `LICENSE` is the Apache License 2.0 text, verbatim. Its APPENDIX (`Copyright [yyyy] [name of
  copyright owner]`) stays as it is: it explains how to write a file header, it is not a form.
- `NOTICE` holds the copyright line naming the people who wrote the code, for example
  `Copyright 2026 Aleksei Nikitin and Roman Golovin`, and any third-party attributions.
- New source files start with an SPDX header and no copyright line, for example
  `// SPDX-License-Identifier: Apache-2.0`. The copyright lives in `NOTICE`.

MIT repositories: `LICENSE` holds the copyright line naming the people who wrote the code, for
example `Copyright (c) 2026 Aleksei Nikitin, Roman Golovin`. SPDX headers are not required.

## Forks

A fork keeps the upstream license.

- Every upstream notice stays byte for byte: never remove or edit an upstream copyright line.
  Upstream contributors keep their copyright.
- MIT forks (Multiplayer, Multiplayer-Compatibility, Project-RimFactory-Revived): add our line
  under the upstream ones, for our changes: `Copyright (c) 2026 Aleksei Nikitin, Roman Golovin`.
- CC BY-NC-SA 4.0 forks (GeologicalLandforms): our changes stay under CC BY-NC-SA 4.0
  (ShareAlike). The repository credits the licensor, states that the material was modified, and
  is not used commercially. It cannot be relicensed to MIT or Apache-2.0.
- A branch we open as a pull request to upstream does not change upstream's `LICENSE`.
- A file a fork takes from one of our own repositories (for example the rimworld-livetests wrapper
  targets, Apache-2.0) keeps its own header and license.

## Contributions

What holds in any case:

- In an Apache-2.0 repository, section 5 of the license already makes a contribution licensed under
  Apache-2.0, unless its author says otherwise.
- A pull request we open to an upstream project is contributed under that project's license.

Outside contributions are **inbound = outbound**: a contribution is accepted under the license of
the repository it is made to, and its author keeps the copyright in what they wrote. GitHub's Terms
of Service (section D.6) say the same for any repository with a license, so contributors sign nothing
and commits need no `Signed-off-by:` line. Each repository's `CONTRIBUTING.md`, or this
organization's default one, states the rule.

## Third-party code

Third-party code that a repository vendors or downloads keeps its own license. The repository lists
it in a third-party notices file (`THIRD-PARTY-NOTICES.txt`) and never ships a dependency whose
license forbids it (for example RIMAPI, GPL-3.0, is never embedded: it is downloaded at build or run time).

## RimWorld content

Ludeon Studios owns RimWorld and its assets; mods may use them only to make RimWorld mods
(https://ludeon.com/blog/?p=370). Repositories never ship decompiled game code or game assets, and
our licenses do not cover them.

## Releases

A release package (the mod folder or zip) ships the repository's `LICENSE`, and its `NOTICE` where
there is one.
