# RimWorld-mods-patches

Maintained patches and compatibility work for RimWorld mods, and the shared harness that tests them in the real game.

Much of the work is about [Multiplayer](https://github.com/rwmt/Multiplayer): fixes to Multiplayer itself, compatibility
patches that keep other mods in sync between players, and live tests that start a host and a client, play through what
a mod does, and compare both games.

## Repositories

Our own:

- [rimworld-livetests](https://github.com/RimWorld-mods-patches/rimworld-livetests): live tests for RimWorld mods in
  the real game, with a runner, a test mod and a Gradle-style wrapper for mod repositories.
- [rimworld-dev-skills](https://github.com/RimWorld-mods-patches/rimworld-dev-skills): shared, portable RimWorld mod
  development skills for building, live validation and RIMAPI debug actions.
- [rimapi-debug-actions](https://github.com/RimWorld-mods-patches/rimapi-debug-actions): a RIMAPI companion mod that
  lists and invokes RimWorld debug actions over HTTP, for mod test automation.
- [realistic-bases](https://github.com/RimWorld-mods-patches/realistic-bases): a mod for terrain-aware, trap-free
  hostile settlements with procedural layouts, defended garrisons and finite supplies.
- [remote-doors](https://github.com/RimWorld-mods-patches/remote-doors): a mod that adds the remote door, a powered door
  held open while it receives electricity, and remote IED traps that are armed only while their power is cut.
- [.github](https://github.com/RimWorld-mods-patches/.github): organization-wide defaults, the licensing policy and the
  contributing guide.

Forks of upstream projects, where we work on our changes:

- [Multiplayer](https://github.com/RimWorld-mods-patches/Multiplayer), a fork of
  [rwmt/Multiplayer](https://github.com/rwmt/Multiplayer): Zetrith's Multiplayer mod for RimWorld.
- [Multiplayer-Compatibility](https://github.com/RimWorld-mods-patches/Multiplayer-Compatibility), a fork of
  [rwmt/Multiplayer-Compatibility](https://github.com/rwmt/Multiplayer-Compatibility): Multiplayer's compatibility
  patches for other mods, with live-test suites for the mods it patches.
- [Project-RimFactory-Revived](https://github.com/RimWorld-mods-patches/Project-RimFactory-Revived), a fork of
  [zymex22/Project-RimFactory-Revived](https://github.com/zymex22/Project-RimFactory-Revived): factory and automation
  buildings for RimWorld.

## Contributing

Contributions are welcome. Before you open a pull request, read
[CONTRIBUTING.md](https://github.com/RimWorld-mods-patches/.github/blob/main/CONTRIBUTING.md): a contribution is
licensed under the license of the repository you submit it to (inbound = outbound).
[LICENSING.md](https://github.com/RimWorld-mods-patches/.github/blob/main/LICENSING.md) is the organization's licensing
policy.
