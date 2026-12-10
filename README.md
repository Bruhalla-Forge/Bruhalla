<p align="center">
  <img src="branding/bruhalla-forge-logo-512.png" alt="Bruhalla Forge logo: a bearded dwarf in a horned helm and sunglasses behind an anvil marked with a B, between two hammers" width="220">
</p>

# Bruhalla Forge

The shared workshop for the **Bruhalla** guild's World of Warcraft addons, built by the guild's developers for **WoW: Forever**, Blizzard's level-60 flavor (client 1.60.1, `## Interface: 16001`). Forever is built on the modern 12.x client, so the modern API and the Midnight-era combat restrictions apply. It is **not** a Classic client, and Classic addon examples usually don't fit it.

Each addon is **its own GitHub repo** in the [Bruhalla-Forge](https://github.com/Bruhalla-Forge) organization. This repo pulls them in as git submodules, together with the shared docs and rules.

## What's here

| Path | What it is |
|---|---|
| `<AddonName>/` | One of our addons, as a submodule. The folder name matches the addon's `.toc`. Today: [`MapWise_DaylightSkin`](https://github.com/Bruhalla-Forge/MapWise_DaylightSkin) |
| `_ref/wow-ui-source/` | Blizzard's UI source for Forever, as a shallow submodule of [Gethe/wow-ui-source](https://github.com/Gethe/wow-ui-source) (`forever` branch). Read-only |
| `branding/` | The Bruhalla guild logo, and the Bruhalla Forge logo used for the GitHub organization (full size, plus a 512 px PNG) |
| `docs/RESOURCES.md` | Blizzard's addon policy, the combat restrictions, CurseForge's rules, and which API reference to trust |
| `CLAUDE.md` | The working rules for this workspace. People should read it too, not just Claude |
| `.claude/agents/` | Claude Code helper agents |

Not in git, on purpose:

- `Custom Map Skin/`: local copies of the third-party addons ours hook (Daylight UI and its modules, MapWise). **They must never be committed**, because their licences don't allow republishing.
- Release zips (`<AddonName>.zip`). They're rebuilt from source for each CurseForge upload.
- Anything else in `_ref/`.

## Getting started

1. Clone with submodules, in a terminal:

   ```
   git clone --recurse-submodules https://github.com/Bruhalla-Forge/Bruhalla.git
   ```

   GitHub Desktop also clones the submodules for you.

2. Put each addon on its `main` branch. Git leaves submodules on a bare commit with no branch, and commits made there can be lost. For each addon folder:

   ```
   git -C MapWise_DaylightSkin checkout main
   ```

   Leave `_ref/wow-ui-source` as it is.

3. If you want to commit to an addon from GitHub Desktop, add its folder to Desktop as its own repository.

4. To hook another addon, install it into your own `Custom Map Skin/` folder from its usual download. That's where the rules expect the reference copies to be. Ask in the team before opening one: some, like DaylightEssentials, are All Rights Reserved and must not be opened at all.

5. To test, put the addon in the Forever client's `Interface\AddOns` folder: either a copy, or a directory junction (`mklink /J`) to the addon folder here. Use `/reload` in game, and install BugSack and BugGrabber to catch errors.

## Making changes

Every change to an addon takes two commits: one in the addon, then one here to move the pointer.

1. Commit in the addon's repo, on `main`.
2. Push the addon.
3. Here in the workspace, stage the addon folder and commit `workspace: bump <AddonName> to <short hash>`.
4. Push the workspace with `git push --recurse-submodules=check`. It refuses if the addon commit isn't on GitHub yet, which would leave everyone else with a broken pointer.

Other rules:

- **Never force-push.** Pull before pushing.
- **Stage files by name** (`git add <file>`). Never stage anything from `Custom Map Skin/`.
- **One logical change per commit.** Message style: `<AddonName or area>: <what changed>`.

The full rules are in [CLAUDE.md](CLAUDE.md).

## Rules for addon code

- **No copying** code, art or text from the addons we hook. Read them to learn what to hook, then write our own.
- **Never edit another addon's files**, even to fix a bug in it. Hook it at runtime from our addon instead, and make sure the host addon keeps working if ours breaks.
- **Check every API call** against this client. Blizzard's generated API docs are in `_ref/wow-ui-source/Interface/AddOns/Blizzard_APIDocumentationGenerated/`. Memory and Retail or Classic examples don't count.
- **Blizzard's addon policy applies:** addons are free, the code stays readable, and there are no donation links or ads in game. See `docs/RESOURCES.md`.

## Licence

Each addon is GPL-3.0 and carries its own `LICENSE` file. Copyright belongs to each addon's authors, as named in that addon's `.toc` and in the GPL notice at the top of its code.

## Developers

The Bruhalla guild members who build these addons:

- **ExGadris**
- **Beard**
