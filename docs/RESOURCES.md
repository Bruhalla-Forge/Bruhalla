# Resources for WoW: Forever addon development

Researched 2026-12-10. Links were checked then; re-check anything older than a patch or two.
"Verified" means read on the page itself; "unverified" means seen only in search results or inferred.

---

## 1. The client we target

**World of Warcraft: Forever** (internal codename "Camelot"): Blizzard's permanent level-60 version of the original continents, launched **2026-11-04**. It is its own game flavor, but a **Mainline-family client**: it runs the modern (12.x / Midnight) UI and API, not the Classic one.

| Fact | Value | Source |
|---|---|---|
| Patch / build | **1.60.1**, latest build **71346** (2026-12-09) | Gethe/wow-ui-source `forever` branch `version.txt` (verified) |
| `.toc` interface | `## Interface: 16001` | warcraft.wiki.gg TOC pages (verified by research worker) |
| Built from | 12.1.5 (build 70448) | [Patch 1.60.1/API changes](https://warcraft.wiki.gg/wiki/Patch_1.60.1/API_changes) |
| Flavor constant | `WOW_PROJECT_CAMELOT`; `.toc` game type `forever`; `-forever` file suffixes | same page |
| Official announcement | Blizzard news post | https://worldofwarcraft.blizzard.com/news/24302093/ |
| Wiki overview | | https://warcraft.wiki.gg/wiki/WoW_Forever |

Forever-specific API changes worth knowing (from the 1.60.1 changes page — confirm in the source before relying on one):
- Realm name/ID APIs return empty or `0`; GUIDs are obfuscated.
- Some unit frames and the minimap header were reskinned — anything anchoring to them needs checking against Forever's source, not Retail's.
- Forever adds its own secret values (e.g. `GetFrameStrata` can return one).

---

## 2. Blizzard's UI Add-On Development Policy

**Canonical:** https://us.forums.blizzard.com/en/wow/t/ui-add-on-development-policy/24534 (verified). Original policy 2009; no later revision date shown. Paraphrased:

1. **Free.** No paid or premium versions, paid downloads, or paid services tied to the addon.
2. **Code visible.** No obfuscation or minifying to hide code.
3. **No harm to realm performance or other players** — no excess chat/addon-message traffic, needless disk loading, or frame-rate drops. Blizzard decides what counts.
4. **No advertising** of goods or services in the addon.
5. **Donations only outside the game** — on the addon's website or download page, never in-game.
6. **Content within the game's ESRB "T" rating.**
7. **Must comply with the WoW Terms of Use and EULA.**
8. **Blizzard may disable any addon functionality** at its discretion.

A 2009 addendum: replacing or muting in-game music/sound is allowed; shipping copyrighted music without permission is not.

**What this means for us:** no donation links or "support me" text inside the addon (chat, options panel, tooltips); plain readable Lua; throttle anything that sends addon messages or runs often.

---

## 3. Midnight-era combat restrictions (apply to Forever)

Not part of the policy, but they decide what an addon *can* do.

- **Blizzard's explanation:** [Combat Philosophy and Addon Disarmament in Midnight](https://news.blizzard.com/en-us/article/24246290/combat-philosophy-and-addon-disarmament-in-midnight) (verified).
  - Combat data is now **secret values**: addons can *display* it (restyle, resize, move) but can't *read or evaluate* it to make decisions.
  - Addons can't reliably tell whether a specific debuff is up or what a cooldown's state is in combat.
  - Still allowed: restyling and moving buffs/debuffs, unit frames, nameplates, cast bars; custom displays of non-secret resources (Runes, Holy Power, …).
- **API side** (from warcraft.wiki.gg [Patch 12.0.0/API changes](https://warcraft.wiki.gg/wiki/Patch_12.0.0/API_changes), verified by research worker):
  - Registering `COMBAT_LOG_EVENT` / `COMBAT_LOG_EVENT_UNFILTERED` now **errors**.
  - Legacy combat-log and action-bar globals removed (e.g. `HasAction`, `GetActionCooldown`).
  - New tooling: `issecretvalue`, `canaccessvalue`, `scrubsecretvalues`, `C_Secrets`, `C_RestrictedActions`, `C_CombatLog.IsCombatLogRestricted`, event `ADDON_RESTRICTION_STATE_CHANGED`, `C_DamageMeter`, DurationObject/CurveObject, `Cooldown:SetCooldownFromDurationObject`.
- Further reading (unverified, linked from the above): [Secret Values](https://warcraft.wiki.gg/wiki/Secret_Values), [Patch 12.0.0 API notes](https://warcraft.wiki.gg/wiki/Patch_12.0.0/API_changes/notes), [Patch 12.0.5 API notes](https://warcraft.wiki.gg/wiki/Patch_12.0.5/API_changes/notes).

**What this means for us:** a skin/UI addon is fine. Anything that reads combat state to decide something (a reminder that checks a buff in combat, a cooldown tracker) must be checked against the secret-value rules first. Wrap reads of possibly-secret values in `issecretvalue` checks.

---

## 4. API references — which to trust for what

| Use it for | Reference | Notes |
|---|---|---|
| **Ground truth: does a function/event exist, what does it take/return** | Blizzard's own API docs, in the UI source: `Interface/AddOns/Blizzard_APIDocumentationGenerated/` (see §6) — or in game, `/api` | Generated by Blizzard, so it matches the client. Signatures only, little behaviour. `/api` not yet tried on Forever. |
| **How a function behaves, examples, gotchas** | warcraft.wiki.gg — [World of Warcraft API](https://warcraft.wiki.gg/wiki/World_of_Warcraft_API), [Widget API](https://warcraft.wiki.gg/wiki/Widget_API), [Events](https://warcraft.wiki.gg/wiki/Events), [Console variables](https://warcraft.wiki.gg/wiki/Console_variables) | Community-written; can lag a patch. Always the successor to the old wowpedia/wowwiki — don't use those. |
| **What changed** | [Patch 1.60.1/API changes](https://warcraft.wiki.gg/wiki/Patch_1.60.1/API_changes) (Forever), [Patch 12.0.0/API changes](https://warcraft.wiki.gg/wiki/Patch_12.0.0/API_changes), [API change summaries](https://warcraft.wiki.gg/wiki/API_change_summaries) | Build-to-build diffs. The 1.60.1 page links a source diff: https://github.com/Gethe/wow-ui-source/compare/12.1.5..forever |
| **How Blizzard's own UI uses it** | The UI source (§6) | Best way to see real usage, mixins, templates, and what's protected. |
| **Enums, global strings** | [Ketho/BlizzardInterfaceResources](https://github.com/Ketho/BlizzardInterfaceResources) (has a `1.60.1` tag) | Generated from Blizzard's data. |
| **Editor checking (optional)** | [Ketho/vscode-wow-api](https://github.com/Ketho/vscode-wow-api) on top of the `sumneko.lua` VS Code extension | Annotations target Mainline 12.0.x, not Forever — expect false "undefined" warnings on Forever-only APIs. Not installed here. |

**Order of trust when they disagree:** Blizzard's generated API docs for this build → the Forever UI source → warcraft.wiki.gg → anything else. A reference addon's usage proves a function exists only if that addon targets 16001.

---

## 5. CurseForge rules that matter

- **Moderation / project rules:** https://support.curseforge.com/support/solutions/articles/9000197279 (verified)
  - Third-party content only with its licence's permission or explicit permission, credited. A fork of a GPL original stays GPL, credits and links the original, and says what changed.
  - Every file update needs a **changelog**. The description must say what the project does.
  - Project avatar: 400×400, not a solid colour, not WebP.
  - Rejected? Appeal or ask — **don't delete and re-upload**. No fake updates or re-uploads.
  - Personal donation links (Ko-fi, Patreon, …) are allowed **at the bottom of the project page**, reasonably sized — which fits Blizzard's rule 5 (outside the game only).
- **Comment / issue-tracker conduct:** https://support.curseforge.com/support/solutions/articles/9000197998--curseforge-website-rules
- **Not yet read** (read before the next new project): CurseForge Terms of Use https://docs.curseforge.com/docs/legal/terms-of-use/ and the Mod Author Terms.
- **Packaging** (standard WoW practice, not on CurseForge's page): one `.zip` with a single top-level folder named after the addon.

---

## 6. Blizzard interface source files

- **Where:** `_ref/wow-ui-source/`, a shallow git submodule of [Gethe/wow-ui-source](https://github.com/Gethe/wow-ui-source) on its `forever` branch (set up 2026-12-10). Read-only; never edit it.
- **Build:** 1.60.1 (71346), commit `733304d`.
- **API docs:** `_ref/wow-ui-source/Interface/AddOns/Blizzard_APIDocumentationGenerated/`.
- **Fresh clone of the workspace:** `git clone --recurse-submodules` fetches it, or `git submodule update --init` in an existing clone.
- **Moving to a new Forever build:** in `_ref/wow-ui-source`, `git fetch --depth 1 origin forever` then `git checkout FETCH_HEAD`. Then in the workspace, `git add _ref/wow-ui-source`, commit `workspace: UI source to <build>`, and update the build line above.
- **Watch out:** `git submodule add --depth 1 -b forever` fails (a shallow clone only fetches the default `live` branch). Clone with `--single-branch -b forever` first, then add the existing folder.
- **Backup source:** `ExportInterfaceFiles code` from the client's console.
