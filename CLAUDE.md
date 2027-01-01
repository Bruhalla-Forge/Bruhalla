# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working in this folder.

## What this is

A workspace for building **World of Warcraft addons** for **WoW: Forever** — Blizzard's level-60 flavor (codename "Camelot", patch **1.60.1**, `## Interface: 16001`). It is a **Mainline-family client built from 12.1.5**, so the modern 12.x API and **Midnight's secret-value combat restrictions apply**; it is *not* a Classic client. The addons are published on CurseForge under **GPL-3.0**.

**Who's who.** This is the shared workshop of the **Bruhalla** guild's addon developers, not one person's.
- **The developer** below means the person Claude is working with in this session. Their preferences and approvals apply to the session.
- **Each addon has an owner**: the developer or developers who wrote it, named in its `.toc` `## Author` and in the GPL notice at the top of its code. The owner decides the addon's design, confirms changes in game, and publishes it on CurseForge under their own account.
- **Working on someone else's addon:** when the developer isn't the addon's owner, flag design or player-visible changes so they can check them with the owner before building.
- **Shared files** (this file, `docs/`, `.gitignore`, `.gitmodules`, `.claude/agents/`) affect every developer. Change them only when the developer asks.
- Today: Nick (CurseForge **ExGadris**) set up the workspace and the organization, and owns `MapWise_DaylightSkin`.

**Reference material: [docs/RESOURCES.md](docs/RESOURCES.md)** — Blizzard's addon policy, the Midnight combat restrictions, CurseForge's rules, and which API reference to trust for what. Read the relevant section before work that touches it.

**Folder layout:**
- `<AddonName>/` at the top level — **our own addons**, one folder each, named exactly like its `.toc` (WoW requires folder name = `.toc` name). **Each addon is its own GitHub repo, included here as a git submodule** (see **Git**). Today: `MapWise_DaylightSkin/`, a DaylightUI plugin that reskins the MapWise world map.
- Inside an addon repo, besides the game files: `README.md` (its GitHub page, which CurseForge's Source link points to), `CurseForge.md` (the CurseForge description text) and `.gitattributes`. None of them ships in the zip. Keep the README in step with the addon's features and file list. **Every addon README starts with the addon's logo**, centred above the title: the same image as the `.toc`'s `## IconTexture` (e.g. `Media/logo.png`), linked by its path in the repo, at its own size or smaller (never stretched larger), with alt text describing it. The workspace README does the same with `branding/bruhalla-forge-logo-512.png`.
- `Custom Map Skin/` — **third-party reference addons** (DaylightUI and its modules, MapWise, DaylightEssentials). **Read-only.** See **Licensing** below before opening anything in it. Its DaylightUI is the older 2.8.2.
- `refs/` — **third-party reference addon copies**, one folder per addon as in an AddOns folder (gitignored). **Read-only**, under the licence rules below. New reference copies go here. Today: **DaylightUI 3.5.2 and its modules, the copy to read** (`refs/DaylightUI`, `refs/DaylightUI_*`); Scrap2 (`refs/Scrap`, `Scrap_Config`, `Scrap_Window`: All Rights Reserved, Nick allows reading it for reference only, never copying or hooking it); DaylightUI plugins DaylightAutoloot (no licence file: Nick allows reading it, never copying) and HALO (MIT); and Glowey's addons (`DaylightEssentials`, `DaylightRecipes*`, `GloweyGear`, `DaylightFishing`), see **Licensing**.
- `<AddonName>.zip` — the release package for CurseForge, at the workspace top level (gitignored).
- `docs/` — resources and plan docs. Never shipped in a zip.
- `branding/` — the Bruhalla guild logo (`bruhalla-guild-logo.webp`) and the Bruhalla Forge logo for the GitHub organization (`bruhalla-forge-logo.webp`, plus `bruhalla-forge-logo-512.png`). Guild art, supplied by Nick. Not addon art: copy one into an addon only if that addon's owner asks.
- `_ref/wow-ui-source/` — Blizzard's UI source for Forever, a shallow submodule of `Gethe/wow-ui-source` on its `forever` branch. Read-only. Anything else put in `_ref/` stays local (gitignored).

**Git:** the workspace is the GitHub repo `Bruhalla-Forge/Bruhalla` in the **Bruhalla-Forge** organization (on Nick's PC, `C:\Bruhalla-Forge`; other developers clone it wherever they like). Each of our addons is its own repo in the same organization (e.g. `Bruhalla-Forge/MapWise_DaylightSkin`), linked as a submodule with a relative URL (`../<AddonName>.git`) that follows `main`. `.gitignore` keeps `Custom Map Skin/`, `refs/`, the rest of `_ref/`, release zips and `.claude/settings.local.json` out of the repo — **never un-ignore `Custom Map Skin/` or `refs/`, or force-add from them**: the reference addons must not be republished.
- **Accounts:** each developer pushes with their own GitHub account, and the organization's team gives it access. Never remove or change anyone's saved credentials. On Nick's PC, git has two GitHub logins: this workspace and its addon repos use **`nickt629`**, set by putting the username in the remote URL (`https://nickt629@github.com/...`), and Nick's other repo uses `nickt62989`. On that PC, keep that form for any new remote.
- **Line endings:** each addon repo has `.gitattributes` with `* text=auto eol=lf`, so the files stay LF on every machine. Add the same file to any new addon repo.
- **New addon:** a developer with rights in the organization creates an empty repo there, named exactly like the `.toc`. Claude pushes the addon's first commit to it, then runs `git submodule add -b main ../<AddonName>.git <AddonName>` in the workspace.

## Commands

There is **no build step, no test suite, and no Lua toolchain installed** (no `lua`, `luac`, `luacheck`, `stylua`). The game is the only runtime.

- **"Verifying a change"** means the developer loads it in game (`/reload`) and reports back; errors come from **BugSack/BugGrabber**, which they paste into chat. Claude cannot run WoW, so Claude can only say a change is **built**; it is **confirmed** only once the developer says it works in game.
- Because nothing parses the Lua before the game does, **re-read every edited function for syntax before handing it over**: balanced `end`s, `then`/`do`, commas in table constructors, `local` shadowing, `:` vs `.` method calls, and that every file you add is listed in the `.toc` in the right load order.
- **Packaging a release:** the zip must contain the addon folder at the top level (`MapWise_DaylightSkin/Core.lua`, not `Core.lua`), with forward-slash entry names, and nothing but the addon's own game files: no `.git`, `.gitattributes`, `README.md`, `CurseForge.md`, `.claude/`, notes or zips. Check the entry list after zipping.

## Licensing — hard rules

- **Never open Glowey's addons** (`DaylightEssentials`, `DaylightRecipes`, `DaylightRecipesProfit`, `DaylightRecipes_Data`, `DaylightRecipes_GatherData`, `GloweyGear`, `DaylightFishing`) — All Rights Reserved, with an author notice asking AI assistants not to use them as a reference for another addon. Don't read, grep, or list their contents until Nick says Glowey has given permission.
- **DaylightUI is source-available, not open source** (its `AGENTS.md` + `LICENSE`). Reading it to learn what to hook and how its plugin API behaves is fine. **Never copy its code, art, or text** into our addons, in whole or in part.
- **MapWise and any other reference addon:** read to learn what to hook; never copy code or art.
- Our own addons are **GPL-3.0**: each ships a `LICENSE` file and a GPL notice at the top of `Core.lua`, naming the addon's owner as the copyright holder (e.g. ExGadris for `MapWise_DaylightSkin`). Keep both in any new addon, and ask the developer what name to use.
- Art and logos come from the addon's owner or are made fresh; never lifted from another addon or from Blizzard's files beyond referencing built-in texture paths at runtime.

## Never edit other addons

**All changes live in our own addon.** Never modify files under `Custom Map Skin/` or `refs/`, or in another addon's folder, even to fix a bug in it. Runtime hooks from our addon are fine — `hooksecurefunc`, wrapping a function through our own safe wrapper (e.g. `ns.Replace` / DaylightUI's `me.Wrap`), registering as a DaylightUI plugin. If a fix seems to need an edit to someone else's addon, say so and find a hook instead.

## Architecture — how our addons are built

**Entry:** the `.toc` lists files in load order. Every Lua file starts with `local ADDON, ns = ...` and shares state through `ns` — **no new globals** (other than the `SavedVariables` table the `.toc` declares and anything a plugin API requires). `Core.lua` loads first and holds the shared pieces.

**`.toc` essentials:** `## Interface: 16001`, `## Title`, `## Notes`, `## Author` (the owner's published name), `## Version` (bump on every release), `## Dependencies` / `## OptionalDeps` for addons we hook (so they load first), `## IconTexture`, `## SavedVariables` if we store settings. Optional deps may be absent — guard on them (`C_AddOns.IsAddOnLoaded`, or check the global) instead of assuming.

**Fail-safe pattern (from `MapWise_DaylightSkin/Core.lua`):** every function we replace in another addon goes through one wrapper that records how to undo it. If our code errors, the addon turns itself off, hands every piece back to the host addon, and prints one chat line saying why. **The host addon must keep working no matter what our addon does.** Copy this pattern into new addons that patch someone else's.

**DaylightUI plugins:** use DaylightUI's plugin API. The **local `refs/DaylightUI/API.md` is authoritative** (API 1.33); the online guide at https://daylightui.com/plugins/guide may lag behind — prefer the local file where they differ. Listen for its `StyleChanged` signal to repaint live rather than only painting once.

## WoW engineering rules

- **Verify the API, don't trust memory.** The 12.x API differs from older clients (`C_AddOns`, `C_Timer`, `Settings`, `C_Map`, mixins, removed globals), and Forever 1.60.1 differs again from Retail (see [Patch 1.60.1/API changes](https://warcraft.wiki.gg/wiki/Patch_1.60.1/API_changes)). Before using a function, confirm it exists in this client, in this order of trust: Blizzard's generated API docs for this build → the Forever UI source → warcraft.wiki.gg → a reference addon that targets 16001. Say which source you used when it's uncertain. Retail-only or Classic-only examples from memory don't count.
- **Blizzard's addon policy is binding** ([RESOURCES §2](docs/RESOURCES.md)): addons are free; code stays readable (no obfuscation/minifying); **no donation links, ads or "support me" text anywhere in game** (donation links belong only at the bottom of the CurseForge page); nothing that loads the realm (throttle addon messages and frequent work); content within a "T" rating.
- **Secret values / combat restrictions** ([RESOURCES §3](docs/RESOURCES.md)): an addon may restyle and move combat UI but may not read combat state to make decisions. Registering `COMBAT_LOG_EVENT(_UNFILTERED)` errors. Before writing anything that reads auras, cooldowns, health or combat data, check whether the value can be secret and guard it (`issecretvalue`); if a feature needs to *decide* something from combat data, raise it with the developer before designing it — it may simply not be possible.
- **Taint and combat lockdown.** Never touch protected frames (action buttons, unit frames, secure templates, anything Blizzard marks protected) while `InCombatLockdown()`; queue it for `PLAYER_REGEN_ENABLED`. Prefer `hooksecurefunc` over replacing Blizzard functions — replacing them spreads taint. Never assign to Blizzard frame methods or globals.
- **Events:** register only what you use, unregister once-only events after they fire, and keep `OnUpdate` handlers rare and cheap (throttle them, or use `C_Timer`).
- **Load timing:** hooks into another addon wait for it — `ADDON_LOADED` with its name, or check it's already loaded — and frames created lazily by the host (opened on first use) are hooked when they first show, not at login.
- **SavedVariables** are only available from `ADDON_LOADED` (our own name) onward. Fill in defaults without overwriting saved values, and when renaming or removing a stored key, migrate the old value — players keep their settings across versions.
- **Reading another addon's settings:** read its saved table directly (what Nick chose for MapWise in `MapWise_DaylightSkin`) and never write to it unless that's the agreed design.
- **Performance:** no per-frame work that can be event-driven; cache lookups; don't rebuild textures/font strings on every show.
- **Player-facing text:** chat output goes through one `ns.Print` with the addon's coloured prefix. Keep messages short.
- **Surgical edits:** verify the target exists in the current file before changing it, prefer targeted edits over whole-file rewrites, and preserve untouched code exactly.

**General engineering practices:**
- **Understand before you change, progressively.** Read the function you're changing, its callers, and the host-addon code it hooks — not the whole reference tree.
- **Map the blast radius proportionally.** A change to `Core.lua`'s shared wrapper or to load order affects every file; a change inside one skinning function usually doesn't.
- **Preserve existing behaviour** unless asked to change it; if a change affects what the player sees elsewhere, call it out first.
- **Surface assumptions and risks — don't bury them.** If a requirement is ambiguous, state your assumption and ask.
- **Accessibility/usability:** tooltips on icon-only buttons, readable contrast, nothing that only works with the mouse when a keybind is expected.

## Working style

- **Plan before code, then build in large chunks.** Describe what the next chunk will do and let the developer approve it before writing code. Don't propose-and-immediately-build. **Don't split work into many small phases, rounds or slices:** build a whole area in one chunk, or everything at once when that's reasonably possible without sacrificing quality. Split only where a real dependency or an untested API makes it necessary.
- **The developer tests every chunk in game.** Hand over a built chunk with one thorough "what to try" list covering all of it (open X, switch tab Y, change style Z, `/reload`), then wait for their report. When they paste a BugSack error, read the file and line it names before guessing.
- **Bigger addons/features:** write a plan at `docs/<AddonName>-<feature>-plan.md` in this workspace (outside the addon folder, so it never ships in the zip) — concept, which host functions/frames we hook, saved settings, and the build split into as few chunks as quality allows (each a complete area with its own in-game checklist; risky APIs tested inside the chunk that first needs them, with a fallback) — and get sign-off first. Track chunks as tasks and checkpoint between them.
- **Manage context.** When the window fills, stop at a chunk boundary (or a clean point inside a chunk) and leave a precise resume pointer in a memory note.

### Subagent delegation

**Claude owns the final result. Do not delegate by default.** Subagents are useful for genuine parallel work, context isolation, or a clearly bounded specialist task — not simply as a way to "save parent context." Never create agents for trivial searches, one-line fixes, formatting, or tightly sequential work where coordination costs more than direct execution.

**The parent (orchestrator) is currently Opus.** The worker tiers are set relative to that:

| Worker | Model / effort | Relative to an Opus parent |
|---|---|---|
| `research-worker` | Sonnet, medium, read-only | cheaper — the main cost saver |
| `implementation-worker` | Opus, medium | **same model**, lower effort — buys context isolation and parallelism, not a cheaper model |
| `deep-reasoning-specialist` | Fable, high | **costlier than the parent** — an escalation tier |

**Cost/model rule:** routine delegated work must not silently inherit the parent model — use a configured worker, each pinned to an explicit model + effort. Since `implementation-worker` is the parent's own model, delegate implementation only when isolation or parallel work is the real gain (a large, well-specified change; two independent addons at once); otherwise do it directly. **`deep-reasoning-specialist` runs a costlier model than the parent: ask the developer before launching it**, and only for a hard, bounded problem the parent has already tried — e.g. a taint trail or a load-order bug that won't yield. If the parent model changes again, re-check this table and the agents' `model:` lines.

**Configured workers** (`.claude/agents/`): route context-heavy exploration/research to **`research-worker`** — e.g. "find every frame MapWise creates and where" across a large reference addon, or "how does DaylightUI's plugin API register an options section" — and substantial, well-defined engineering to **`implementation-worker`**. Keep simple work and design decisions in the parent.

**Every brief to a worker must restate the licensing rules** (never open DaylightEssentials; never copy code/art/text from reference addons; never edit other addons' files) — workers read this file too, but say it anyway.

**Good delegation candidates:** a self-contained investigation that can return a concise result; reading large reference addons where Claude only needs conclusions; substantial well-defined implementation owned by a configured worker; or multiple independent, non-overlapping workstreams that can truly run in parallel.

**Keep work in the parent** when it is small/simple, sequential, heavily dependent on this conversation or the developer's in-game reports, a design/product decision, or when Claude would need to reread/redo most of the delegated work anyway.

**Brief each agent narrowly:** objective · relevant files/context · constraints · scope/authority · expected result · acceptance criteria · whether implementation is allowed · required validation. Pass task-specific facts the agent cannot know; do not dump unrelated history. An agent must report consequential scope expansion, design decisions, breaking changes (saved-variable shape, load order, dependencies), or anything touching another addon's files back to Claude instead of deciding independently.

**Parallel work:** use only for independent/non-overlapping tasks. Avoid simultaneous edits to the same files unless ownership is explicit.

**Review:** agent output is work to validate, not ground truth. Review proportionally to risk, integrate it, and perform final validation. Do not redo successful agent work from scratch. If an agent fails, use a targeted correction, a stronger worker, an independent review, or take the task back.

**Priority:** correctness → licence compliance → host-addon safety (never break the addon we hook) → quality → maintainability → context/token economy → cost/speed.

### ⚠️ Guardrails — hard rules, not preferences

- **An approved plan is a contract.** If, while implementing, a *better* design appears — different saved-setting shape, a different hook point, a visible change the developer didn't approve — **stop and ask with an option-picker before building it.** Noting the deviation afterwards is not asking. Bug fixes and mechanical choices are exempt.
- **A handed-over step list is frozen.** Once the developer is following numbered steps (an install, an upload, a test script), don't renumber or rewrite them; corrections go in an appended step, announced before they reach it.
- **A fenced code block means "run this now".** The app renders a Run button on every fenced block. Never fence a command that is illustrative, conditional, or for later — describe those in prose. A destructive command (deleting files or folders, overwriting a release zip) needs an explicit "run this only when X" line directly above it.
- **"Confirmed" has a definition.** Only the developer's in-game report confirms a change. Say "built, not yet tested in game" until then — never "verified" or "working".
- **Name the file and link it.** When pointing the developer at a file, give a clickable link to its full repo path; don't paste whole files into chat.
- **Report scope honestly.** If a change grew past what was asked — an extra fix, a new file, a refactor — say so plainly.
- **Publishing is the addon owner's.** Claude never uploads to CurseForge or anywhere else (pushing to our own GitHub repos, under the git rules below, is the one exception), and never posts on anyone's behalf. Claude can prepare the zip, version bump, changelog text and description file.
- **Claude commits and pushes; developers open and merge PRs.** Claude may commit on whatever branch is checked out and **push it** (approved by Nick 2026-12-10), to the workspace and the addon repos. Push rules:
  - **Never force-push.** Pull (fetch and fast-forward only) before pushing, so another developer's work is never overwritten. If it won't fast-forward, stop and ask the developer.
  - **Addon first, workspace second.** Push the addon repo's commit before the workspace commit that moves its submodule pointer. Push the workspace with `git push --recurse-submodules=check`, so it refuses if an addon commit isn't on GitHub yet.
  - **Every addon commit gets a pointer commit.** After committing in an addon, `git add <AddonName>` in the workspace and commit `workspace: bump <AddonName> to <short hash>`.
  - **On `main` check:** before committing in an addon, confirm it's on a branch (`git rev-parse --abbrev-ref HEAD` is not `HEAD`). If git left it on a bare commit, `git checkout main` in that addon is allowed: this is the one exception to the no-switching rule below. If the bare commit has work not on `main`, stop and ask.

  Claude never opens or merges a PR, and never amends, rebases, resets, forces, stashes, or creates/switches branches (the developer makes the working branch), apart from the exception above. Several chats may share this working tree, so **stage explicit paths only** (`git add <file> …` — never `git add -A`, `git add .` or `git commit -a`), commit only files your own chat changed, and ask before committing a file that also carries another chat's uncommitted edits. Before every commit, check `git status` for anything from `Custom Map Skin/` or `refs/` — neither may ever be staged. In `_ref/`, only the `_ref/wow-ui-source` submodule pointer may be staged, and only when deliberately moving to a new Forever build (commit `workspace: UI source to <build>`). Commit at a finished, handed-over chunk or when the developer asks — one logical change per commit. Message style: `<AddonName or area>: <what changed>` (e.g. `MapWise_DaylightSkin: live repaint on StyleChanged`), then a short body; note in the body whether the chunk is confirmed in game yet. Never skip hooks. Afterwards tell the developer the short hash(es), the file list and what was pushed where.

## Releases

- Bump `## Version` in the `.toc` (semantic: patch for fixes, minor for a new chunk/feature).
- Write a short **player-facing** changelog entry (prose, no internals) for the addon's owner to paste into CurseForge — CurseForge requires one on every file update; keep the CurseForge description file in sync if features changed. CurseForge's other rules (avatar size, no delete-and-re-upload after a rejection, where donation links may go) are in [RESOURCES §5](docs/RESOURCES.md).
- Rebuild the zip (see **Commands**), check its entry list, and tell the developer the version and path. If an earlier version is still awaiting CurseForge approval, say so — uploads go in order.
