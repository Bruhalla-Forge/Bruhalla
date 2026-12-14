# EmberSoul Coffers: plan

Owner: Nick (CurseForge **ExGadris**). Written 2026-12-10. Status: **signed off by Nick on 2026-12-10, with every recommended default in §11 accepted.** Nothing is built yet.

**Source keys.** All paths are under `_ref/wow-ui-source/Interface/AddOns/`. **AHD** = `Blizzard_APIDocumentationGenerated/AuctionHouseDocumentation.lua`. **AHF** = `Blizzard_AuctionHouseUI/Shared/Blizzard_AuctionHouseFrame.lua`. **MF** = `Blizzard_MailFrame/MailFrame.lua`. **MID** = `MailInfoDocumentation.lua`. **TSD** = `TradeSkillUIDocumentation.lua`. **TST** = `TradeSkillUITypesDocumentation.lua`. **PF** = `Blizzard_Professions/Blizzard_ProfessionsFrame.lua` (base Lua; it loads on Forever too, `Blizzard_Professions.toc:20`). **CAM** = `Blizzard_Professions/Camelot/Blizzard_ProfessionsFrame.lua` (Forever's overrides, toc:21). **BPT** = `Blizzard_ProfessionsTemplates`. **ID** = `ItemDocumentation.lua`. **CD** = `ContainerDocumentation.lua`.

**Status codes.** **V** = in the generated docs for build 71346. **V-src** = exists because Forever's own UI calls it. **U** = UNVERIFIED. **Absent** = in neither the docs nor the source.

---

## 1. What it is

EmberSoul Coffers is an all-in-one gold addon for WoW: Forever 1.60.1 (`## Interface: 16001`). It has one dark, class-coloured window. The window holds the Auction House (browse, buy, sell with rules, my auctions, full scans), a price database with tooltip lines, crafting profit, a profession-window takeover, a gold ledger (loot, vendors, quests, trades, travel, training, mail) and charts of prices and gold over time. It ships standalone, and later as a module of Nick's **EmberSoul UI** suite under the same folder and `.toc` name, so settings carry over. Neither needs the other. Licence: GPL-3.0. Copyright holder: ExGadris.

## 2. Scope for v1

| Mockup screen | v1 features |
|---|---|
| **Main / Overview** | Gold on hand (all characters, per-character filter). Today's net, 30-day net, gold on the market. Gold-over-time chart (7D/14D/30D/All). "Where it came from" bars and a spent breakdown. "Best moves" cards: a profitable craft, a buy deal, undercut auctions, mail waiting. Recent activity. Status bar: AH open, search queue, next full scan. |
| **Browse** | Search with filters (deals only, usable by me, level range, categories). Rows: listed, lowest each, usual, % vs usual. Detail pane: 14-day lowest-vs-usual chart, ~sells per day, you own, quantity stepper, average each, Bid and Buy now. Shopping-list panel ("Search them all"). Price re-checked at buy time. A second confirm above 120% of usual. |
| **Sell** | Bag items grouped under sell rules: Ready / Holding / Needs a price. Ready-made rules (Quick sale, Copper under, Match the market, Patient seller, Crafter's margin, more) or your own: undercut by % or a fixed amount (e.g. 2s) or match; a floor (craft cost / % of usual / fixed / none); what to do below the floor; what to do when nobody is selling; duration. Each rule has a plain-words sentence and an example. Detail pane: price each, quantity, duration, total, cut, deposit, you receive. Skip / Post. **Post next** button and key. |
| **My auctions** | Tiles: listed, undercut, sold today, expired. Tabs. **Cancel next undercut** and **Repost next expired**, one press each. "Collect from mailbox" link. A chat alert when undercut while at the AH. |
| **Crafting: What to make** | Crafter and profession picker. Filters: profitable only, can craft now, sells ≥ 10 a day. Cost, sells for, profit, margin, sold a day. Each reagent priced at the cheapest of AH, vendor, or crafting it (one level deep). Detail pane: missing reagents, Add to shopping list, Buy missing, Craft N. |
| **Professions: Recipes** | Character switcher (alts read-only from cache). Profession tabs with skill bars. Categories. Filters: Can make, Skill-ups, Profitable, Favourites. Difficulty colours (orange / yellow / green / grey). Cooldowns. "Can make" across bags, banks and alts. Queue plus shopping list (Copy list, open it at the AH). **Craft next** key. Create all / One at a time. Enchant target picker ("Put it on": equipped slot or from your bags). "Open <profession>". "Use the game's own profession window" button. |
| **ProfessionWindow** | A compact Coffers window where the game's profession window would open. "Full window" jumps to Crafting. Same filters and Create all / One at a time. "Moving or Escape stops it." |
| **Ledger** | Everything / Earned / Spent. Character chips. 14-day bars. Earned-from and spent-on totals, including Travel and Training. Entry table. Copy as text. A "Balanced" check against real gold. |
| **Insights** | Per-item price history (lowest, usual, listed) with hover. At a glance: usual, week trend, range, swings. "You:" line. Day-of-week pattern. Best earners over 30 days. Storage-use estimate. |
| **Appearance** | Look profile per character. Colour scheme: EmberSoul (the brand theme), class colour (with Ember or class-coloured action buttons), or custom colours. Gradient strength, background opacity, corners, motion (Off / Subtle / Full, plus Replay), font size, window scale. Live preview. Import / Share / Reset. |
| **Tooltip** | Usual price, lowest now, ~sells per day, used in N of your recipes, you own (and where), scan age. Lines chosen in Settings. |
| **Mailbox** | Helper panel beside the game's mail window: letters, gold waiting, groups (auction sales, bought, expired, from players, COD skipped). **Collect next** / **Gold next**, one letter per press (see §11 decision 8). Progress. Stops when bags are full. |
| **Welcome** | Three steps: colour scheme (EmberSoul, my class colour, or make my own; the setup window recolours live as you pick; use it on all characters or just this one; with class colour, Ember or class-coloured buttons), who runs the AH window, your market. Then a "press Full scan" hint. |

**Out of scope for v1, or later:**
- The DaylightUI compatibility skin. A separate addon, using our theme API (§4).
- Auto-sell junk and auto-repair (`C_MerchantFrame.SellAllJunkItems` is V, MerchantFrameDocumentation.lua:52-88, but later).
- Sending mail. Deleting mail.
- A "My bids" tab. Bidding from Browse is in v1.
- AH favourites, guild bank, battle pets.
- Crafting orders. Camelot has none.
- Addon-message syncing.

## 3. Names and files

| Item | Value |
|---|---|
| Folder / `.toc` | `EmberSoul_Coffers` |
| `## Title` | EmberSoul Coffers |
| Slash | `/coffers`, suggested alias `/cof`. Sub-commands: `look`, `ah`, `craft`, `ledger`, `reset` (window position), `probe` (read-only test dumps; `probe fail` forces a test error), `help`. |
| SavedVariables | `EmberSoulCoffersDB`: one account-wide table with per-character parts inside. The name never changes between standalone and suite builds. |
| `.toc` lines | `Interface: 16001`, `Title`, `Notes`, `Author: ExGadris`, `Version: 0.1.0`, `IconTexture: Interface\AddOns\EmberSoul_Coffers\Media\logo.png`, `SavedVariables: EmberSoulCoffersDB`, `AddonCompartmentFunc`, `AddonCompartmentFuncOnEnter`, `AddonCompartmentFuncOnLeave`, `OptionalDeps: DaylightUI, DaylightUI_AuctionHouse` (so we can detect them). `Bindings.xml` is not listed; it loads by name from the addon root (U, T10). |

**Globals.** CLAUDE.md allows only the SavedVariables table plus what an API requires. Our list:
- **Required by the client:** `EmberSoulCoffersDB`; the `SLASH_EMBERSOULCOFFERS1/2` strings and the `SlashCmdList` entry; `BINDING_HEADER_*` / `BINDING_NAME_*` strings; the three compartment functions (the client looks them up with `_G[name]`, AddonCompartment.lua:124); global names on the key buttons (Post next, Craft next, Toggle) so a binding can click them (U, T10).
- **The one exception:** the window name `EmberSoulCoffersFrame`, because `UISpecialFrames` (Escape) takes frame names (UIParentPanelManager.lua:21, 1106-1116).
- **Approved by Nick (§11 decision 2):** `EmberSoulCoffersAPI`, one table with a documented, stable surface.

**Files in load order:**
`Core.lua` → `Data.lua` → `Theme.lua` → `Inventory.lua` → `Prices.lua` → `Scan.lua` → `UI/Widgets.lua` → `UI/Charts.lua` → `UI/Window.lua` → `Tooltip.lua` → `AH/Takeover.lua` → `AH/Browse.lua` → `AH/Shopping.lua` → `AH/Rules.lua` → `AH/Sell.lua` → `AH/MyAuctions.lua` → `Craft/Recipes.lua` → `Craft/Takeover.lua` → `Craft/Queue.lua` → `Craft/WhatToMake.lua` → `Craft/RecipesPage.lua` → `Craft/ProfessionWindow.lua` → `Gold/Ledger.lua` → `Gold/Mail.lua` → `Gold/LedgerPage.lua` → `Gold/Insights.lua` → `Overview.lua` → `Look/Appearance.lua` → `Look/Share.lua` → `Setup/Welcome.lua` → `Setup/Settings.lua`.

Files added in a later chunk are appended to the `.toc` at the right place when that chunk is built.

**Shipped game files:** the Lua above, `Bindings.xml`, `Media/` (the emblem and logo from Nick's EmberSoul brand kit as TGA/PNG, masks; the Cinzel and Inter fonts with their `OFL.txt` files, per §11 decision 4), and `LICENSE` (GPL-3.0). A GPL notice heads `Core.lua`.

**Repo files that do not ship:** `README.md` (starts with the logo, centred, linked to `Media/logo.png` at its own size or smaller, with alt text), `CurseForge.md`, `.gitattributes` (`* text=auto eol=lf`).

**Logo:** Nick supplies it, or one is made fresh.

**Repo:**
1. Nick creates an empty repo, `Bruhalla-Forge/EmberSoul_Coffers`.
2. Claude pushes the first commit. On Nick's PC the remote is `https://nickt629@github.com/...`.
3. In the workspace: `git submodule add -b main ../EmberSoul_Coffers.git EmberSoul_Coffers`, then commit the pointer.

## 4. Architecture

**ns layout.** Every file starts with `local ADDON, ns = ...`. Modules are tables on `ns`: `Data`, `Theme`, `Inv`, `Prices`, `Scan`, `UI`, `AH`, `Craft`, `Ledger`, `Mail`, `Look`. Pages register with `ns.UI.AddPage(id, builder)`, are built on first show, and refresh on signals.

**Event hub (Core.lua).**
- One event frame. `ns.On(event, fn)` / `ns.Off(event, fn)` register only what is in use.
- `ns.Emit(signal, ...)` / `ns.Listen(signal, fn)`: `PricesChanged`, `InventoryChanged`, `LedgerChanged`, `RecipesChanged`, `ThemeChanged`, `OwnerChanged`, `AHOpen`, `AHClosed`.
- Bag work is debounced on `BAG_UPDATE_DELAYED`. Nothing runs per frame except engine animations.

**One `ns.Print`** with a coloured `EmberSoul Coffers:` prefix. Short messages.

**Secret guard.** `ns.IsSecret(v)` calls `issecretvalue(v)` directly (V, FrameScriptDocumentation.lua:287). No fallback that silently passes values through.

**Theme tokens (Theme.lua).** `ns.Theme.tokens`:
- Colours: `accentA`, `accentB`, `action`, `actionHi`, `bg`, `bgAlpha`, `panel`, `row`, `rowHover`, `border`, `text`, `textDim`, `good`, `warn`, `bad`, `gold`, `silver`, `copper`.
- **Brand defaults** come from Nick's EmberSoul UI brand kit (`guidelines/tokens.json`), converted to 0–1 channels in `Theme.lua`: background `#100C14`, panel `#1B1422`, raised `#271C30`, border `#49334F`, ember `#F36A24` and ember bright `#FFB54A` (action buttons, warnings), soul `#9461C2` and soul dark `#583577` (highlights), text `#F3E5D8`, muted `#B6A5BC`, success `#65B88A`, danger `#E65B59`. The kit's guide applies: glow only on selected states and branding, borders and labels as well as colour for status, class colours kept, nothing that resembles DaylightUI.
- Look: `gradStrength`, `gradDir`, `corner` (sharp / soft / round), `fontHead` (Cinzel), `fontBody` (Inter), `fontSize`, `fontFlags`, `scale`.
- **Fonts are tokens like the colours** (Nick, 2026-12-10), so EmberSoul UI, or any other UI addon, can swap them through `EmberSoulCoffersAPI.Theme.SetOverride`. Every font string is set through one helper that falls back to the game font if a font file fails to load. Cinzel and Inter ship as variable fonts; whether the game draws them at the right weight is tested in chunk 1 (T32).
- Motion: `fadeIn`, `fadeOut`, `slideDist`, `slideTime`. Off = 0. Subtle ≈ 0.12 s / 4 px. Full ≈ 0.18 s fade, 10 px over 0.22 s.

**Colour schemes.** Picked in Welcome and on Appearance. Every scheme keeps the plum surfaces and ivory text. **EmberSoul:** highlights soul purple, action buttons ember, the window's top edge ember into soul. **Class colour:** the highlight becomes the logged-in character's class colour (`C_ClassColor.GetClassColor` with `UnitClass` classFile), and the top edge runs class colour into soul; action buttons stay ember unless the player picks class-coloured buttons. Text on a coloured button is dark or ivory, chosen by the colour's brightness, so Priest white and Rogue yellow stay readable. **Custom:** starts from EmberSoul with the player's own two stops. Headings use Cinzel, the body uses Inter. `Texture:SetGradient` takes two `CreateColor` stops, horizontal or vertical only. Widgets read tokens at paint time and repaint on `ThemeChanged`. Layers apply in order: look profile, suite override, skin override. `ns.Theme.SetOverride(source, tbl)` / `ClearOverride(source)` let the suite or a later DaylightUI skin restyle without patching. Fades and slides use AnimationGroup Alpha / Translation, with the end state set in `OnFinished`.

**Fail-safe** (the idea of our own `MapWise_DaylightSkin/Core.lua`):
- **Everything runs through `ns.Guard`**: event and signal handlers, `OnClick` / `OnUpdate` / `OnShow` scripts, `hooksecurefunc` callbacks, the tooltip post-call and every `C_Timer` callback. `ns.Guard` uses `pcall`.
- Each piece we change records an undo: unpark `AuctionHouseFrame`, unpark `ProfessionsFrame`, release override bindings, set the tooltip flag off (post-calls cannot be removed).
- **On any error anywhere, both host windows are handed back** (undo runs newest-first; anything combat-locked is queued for `PLAYER_REGEN_ENABLED`). Then, by default, the whole addon turns off for the session and prints one line, as the house pattern does. §11 decision 5 asks whether recording modules may keep running instead.
- `ns.Replace(owner, key, fn)` exists for the rare case we wrap another addon's function. It restores the original only if nobody replaced it after us. Blizzard functions and frame methods are never assigned.

The rule: **the game's AH and profession windows must keep working whatever our code does.**

**Window ownership.** Settings `owners.ah` and `owners.prof`, each `"coffers" | "daylight" | "blizzard"`.
- `daylight` is offered only if `C_AddOns.IsAddOnLoaded("DaylightUI_AuctionHouse")`, or DaylightUI's Craft module is on for professions (how to tell is read from DaylightUI's `API.md` in chunk 2).
- If "coffers" is picked while DaylightUI's module is active, we do not park. We print where to turn DaylightUI's module off, so two addons never park one frame.
- In the other modes we still capture prices, cache recipes, add tooltip lines, and show a small "Full scan" bar near the AH.

**Parking the AuctionHouseFrame.** It is an unprotected UIPanel per its XML (AHF `.xml:4`, AHF:8), but parking is treated as taint-risky until T2 says otherwise. Hiding it calls `C_AuctionHouse.CloseAuctionHouse` (AHF:448-458), so we never hide it.
1. After `ADDON_LOADED "Blizzard_AuctionHouseUI"`, hook `ShowAuctionHouseFrame` with `hooksecurefunc` (Bootstrap.lua:7).
2. Only out of combat: keep the frame shown, set alpha 0, `EnableMouse(false)`, and move it off-screen once after the panel manager has placed it. A `hooksecurefunc` on its `Show` re-applies alpha and mouse. We do not keep calling `SetPoint` on the managed panel; T2 checks whether the panel manager moves it back.
3. Record the undo and show our window at HIGH strata.
- If combat is on at open, we leave Blizzard's window alone.
- Closing our window calls `C_AuctionHouse.CloseAuctionHouse()`. `AUCTION_HOUSE_CLOSED` closes our AH view.
- While parked, Blizzard's frame still opens bags, queries favourites and handles results (AHF:389-405). Accepted. We never write its saved variables.

**Parking the ProfessionsFrame.** Forever uses Camelot overrides on top of the base Lua. The Camelot frame is both a profession **BookPage** (overview, shown with no trade skill open) and a crafting page with right-hand profession tabs.
- Base `OnShow` (PF:520-532) runs `RefreshRightTabs` and `RecastSelectedProfession`. Camelot's version re-casts the last profession's spell (`tab:CastProfessionSpell`, CAM:91-108) or shows the BookPage.
- Base `OnHide` (PF:534-552) calls `C_TradeSkillUI.CloseTradeSkill`.
- Camelot `OnTradeSkillClosed` (CAM:128-134) keeps the frame open if the BookPage shows; otherwise it calls `HideUIPanel(self)`.
- Tabs show only if `CanTradeSkillShowCraftingUI(spellID)` passes (CAM:42-62).

Our design:
1. Park with a `HookScript("OnShow")` on `ProfessionsFrame` (HookScript V, SimpleScriptRegionAPIDocumentation.lua:365), not only on `TRADE_SKILL_SHOW`. Same method as the AH, and only out of combat (`ns.AfterCombat`).
2. **BookPage showing** (no trade skill): our window shows the Recipes page for this character. Its "Open <profession>" buttons are `SecureActionButtonTemplate` spell buttons, attributes set out of combat.
3. **Trade skill open**: our compact profession window shows.
4. `TRADE_SKILL_CLOSE` with the BookPage up: our window goes back to Recipes. Without it, Blizzard hides the frame and we close.
5. Closing our window calls `HideUIPanel(ProfessionsFrame)` (Blizzard's own path) out of combat, queued in combat.
6. Linked, guild and NPC crafting views go back to Blizzard's window.

**Combat.**
- Our window is a plain unprotected frame. It is not put in `UIPanelWindows`; it uses `UISpecialFrames` for Escape.
- `ns.AfterCombat(fn)` queues parking, unparking of a protected frame, secure attributes and override bindings for `PLAYER_REGEN_ENABLED`.
- No tooltip lines while `InCombatLockdown()`.
- Craft buttons are disabled in combat until T21 says otherwise.

## 5. Data and saved settings

```lua
EmberSoulCoffersDB = {
  version = 1,
  setup = { done = false, market = nil },          -- market chosen in Welcome
  settings = {
    owners = { ah = "coffers", prof = "coffers" },
    tooltip = { usual = true, lowest = true, perDay = true, usedIn = true, own = true, age = true },
    alerts = { undercut = true },
    ahCutPct = 5, ahCutMeasured = false,           -- until T28
    window = { point = "CENTER", x = 0, y = 0, page = "overview" },
  },
  looks = { Default = { scheme = "embersoul", buttons = "ember", a = {.95,.42,.14}, b = {.58,.38,.76},
            dir = "HORIZONTAL", strength = 60, opacity = 95, corner = "soft",
            motion = "full", fontSize = 13, scale = 1 } },
  lookByChar = { [charKey] = "Default" },
  markets = { [marketKey] = {
      lastFullScan = 0,
      items = { [itemID] = { cur = { min, qty, seenAt },
                             d = { [day] = { min, qty } },      -- daily, 90 days
                             w = { [week] = { min, qty } } } } } },  -- weekly, 104 weeks
  vendor = { [itemID] = buyPriceCopper },
  costBasis = { [itemID] = { qty, copper } },      -- account-wide; items move by mail
  rules = { [id] = { name, mode, pct, amt, floor, floorPct, floorFixed, below, empty, dur } },
  ruleGroups = { { name, ruleID, items = { itemID, ... } } },
  shopping = { items = { [itemID] = qty }, queue = { { recipeID, charKey, count } } },
  chars = { [charKey] = {
      name, realm, class, faction, market, money, lastSeen,
      ledger = { days = { [day] = { [source] = { inn, out } } },
                 recent = { ring of 1000 { t, src, copper, detail } } },
      inv = { bags = { [itemID] = n }, bank = { [itemID] = n }, bankAt = 0 },
      auctions = { at, list = { { itemID, qty, buyout, status } } },
      mailWaiting = { copper, count, at },
      prof = { [skillLineID] = { name, skill, max, scannedAt, categories = {...},
               recipes = { [recipeID] = { name, icon, cat, learned, fav, difficulty,
                           out, qMin, qMax, reagents = { { ids = {...}, qty } }, cdExpiry, enchant } } } } } },
}
```

- **Keys are fixed before any data is written.** `marketKey` = region label plus ruleset (e.g. `US-PvE`), plus `-Alliance`/`-Horde` if T1 shows a per-faction AH. `charKey = name .. "-" .. GetNormalizedRealmName()`, or `name .. "-" .. marketKey` if the realm comes back empty (RESOURCES §1). Price, ledger and scan writes stay off until the Welcome market step is done. A later change of key format gets a migration that re-keys old data.
- **Ledger sources:** loot, vendorSale, vendorBuy, repair, quest, trade, mailPlayer, ahSale, ahBuy, ahDeposit, ahCancel, travel, training, notSeen, other.
- `day = floor(time()/86400)`, `week = floor(day/7)`. All money is integer copper.
- **Defaults:** recursive `ns.Data.Fill(saved, defaults)` at `ADDON_LOADED` for our name. It never overwrites.
- **Migration:** `version` is an integer; `migrations[n]` run in order and move old keys to new ones. **If the saved version is newer than the code, the addon runs read-only**: every writer (prices, ledger, inventory, recipes) is off for the session, and one chat line says so.
- **Secrets are never stored.** Every value is checked with `ns.IsSecret` first; a secret value drops that row.
- **Usual price** = median of daily mins over 14 days (at least 3 points), else the last seen. **Sells per day** is estimated from day-over-day drops in listed quantity plus your own sales, always shown with "~", hidden when data is thin.
- **Pruning** on login, spread over frames: daily points older than 90 days fold into weeks; weeks older than 104 are dropped; items unseen for 180 days are dropped unless owned, in a rule, or a cached reagent. Ledger day totals are kept; the entry ring is 1000 per character.
- **Budget:** under about 5 MB. Insights shows an estimate. T13 sets the real limit.

## 6. Game API we rely on

### Auction House

| API / event | Purpose | Status + source | Click / secret notes |
|---|---|---|---|
| `AUCTION_HOUSE_SHOW` / `_CLOSED` / `_DISABLED` | Session | V, AHD:1157-1167, 1234 | No payload. Frame may not exist yet at SHOW. |
| `AuctionHouseFrame` (LoD) | Parking target | V-src, `.xml:4`, AHF:8 | Unprotected UIPanel per XML. OnHide closes the AH. T2. |
| `CloseAuctionHouse` | Close session | V, AHD:78 | None. |
| `SendBrowseQuery`, `GetBrowseResults`, `HasFullBrowseResults`, `RequestMoreBrowseResults` | Browse; minPrice + totalQuantity per itemKey | V, AHD:1020, 215, 721, 950 | Throttled system; no number given. |
| `SendSearchQuery`, `SendSellSearchQuery` + item/commodity result reads | One item's listings | V, AHD:1030-1057, 239-532 | **100 calls/min** (doc text). |
| `IsThrottledMessageSystemReady`, `AUCTION_HOUSE_THROTTLED_*` | Queue gate | V, AHD:824, 1283-1312 | Drives our queue. |
| `ReplicateItems`, `GetNumReplicateItems`, `GetReplicateItemInfo` | Full scan | V, AHD:945, 551-686 | 15-min account-wide cooldown is wiki only, **U** (T5). `hasAllInfo`. Click-started. |
| `MakeItemKey`, `GetItemKeyInfo`, `GetItemCommodityStatus` | Keys, item vs commodity | V, AHD:833, 295-340 | Nil until `ITEM_KEY_ITEM_INFO_RECEIVED`. |
| `SearchForItemKeys` | Shopping-list batch lookup | V, AHD:1009 | Result event **U** (T26). |
| `PlaceBid(auctionID, amount)` | Buy out or bid | V, AHD:851 | **HasRestrictions**. One press per call. |
| `StartCommoditiesPurchase(itemID, qty)` → `ConfirmCommoditiesPurchase(itemID, qty)` | Commodity buy | V, AHD:1079-1089, 83-92 | Two arguments each (Blizzard passes a third at AHF:847; we follow the docs). Only Start is restricted; Confirm stays on a second press anyway. |
| `PostItem(loc, dur, qty, bid?, buyout?)` / `ConfirmPostItem` | Post item | V, AHD:883-895, 107-121 | **HasRestrictions**. Confirm after `AUCTION_HOUSE_POST_WARNING`, same args. |
| `PostCommodity(loc, dur, qty, unitPrice)` / `ConfirmPostCommodity` | Post commodity | V, AHD:864-875, 93-106 | **HasRestrictions**. |
| `CalculateItemDeposit(loc, dur, qty)` / `CalculateCommodityDeposit(itemID, dur, qty)` | Live deposit | V, AHD:10-43 | Unrestricted. |
| `GetAvailablePostCount(loc)`, `IsSellItemValid(loc, false)` | Sell checks | V, AHD:162-169, 809-817 | Pass `false` to avoid error spam. |
| `ItemLocation:CreateFromBagAndSlot(bag, slot)`, `CreateFromEquipmentSlot(slot)` | Build ItemLocations | V-src, `Blizzard_ObjectAPI/Mainline/ItemLocation.lua:9, 15` | Sell, stacks and splits work from bag-slot locations. |
| `QueryOwnedAuctions`, `GetOwnedAuctions`, `OWNED_AUCTIONS_UPDATED` | My auctions | V, AHD:913, 590, 1484 | Status Active / Sold. |
| `CancelAuction`, `GetCancelCost` | Cancel | V, AHD:44-69, 224 | **HasRestrictions**. Show the cost first. |
| Purchase / post / notify events | Ledger context, alerts | V, AHD:1103-1395 | No secret payloads. |

**Duration** is a luaIndex 1-3 everywhere (deposit, post). Labels come from `AUCTION_DURATION_ONE/TWO/THREE`; the hours behind them are **U** (T7).

### Mail, money, loot, vendor, travel, training

| API / event | Purpose | Status + source | Notes |
|---|---|---|---|
| `GetMoney`, `PLAYER_MONEY` | Ledger anchor | V, PlayerScript:642; CurrencyInfo:634 | Not flagged secret. Diff against `lastMoney`. |
| `GetInboxNumItems`, `GetInboxHeaderInfo` | Inbox read | V-src, MF:317, 340 | Skip COD and GM mail (MF:1554-1568). |
| `GetInboxText`, `GetInboxInvoiceInfo` | AH invoice | V-src, MF:781, 790 | Seller net = bid + deposit − consignment (MF:836). Marking read **U** (T28). |
| `TakeInboxMoney`, `TakeInboxItem` | Collect | V-src, MF:1650, 1653 | Async. One call per press. |
| `C_Mail.HasInboxMoney`, `IsCommandPending`, `CanCheckInbox` | Gating | V, MID:36, 60, 10 | Next press is enabled only when nothing is pending. |
| `C_Mail.SetOpeningAll` | Open-all flag | V, MID:68 | Not used in v1 (no open-all run). |
| `CheckInbox` | Refresh | V-src, MF:244 | Gate with `CanCheckInbox`. |
| `MAIL_SHOW`, `_CLOSED`, `_INBOX_UPDATE`, `_FAILED`, `_SUCCESS` | Collector state | V, MID:82-184 | — |
| `MERCHANT_SHOW` / `_CLOSED`, `C_MerchantFrame.GetItemInfo` | Vendor context, buy prices | V, MerchantFrameDocumentation:93-120, 26 | — |
| `GetRepairAllCost` | Repair context | V-src, MerchantFrame.lua:961 | Read only. |
| `LOOT_OPENED` / `LOOT_SLOT_CLEARED` / `LOOT_CLOSED`, `GetLootSlotInfo` | Loot context | V; GetLootSlotInfo V-src, LootFrame:228 | Guard with `ns.IsSecret` (T30). |
| `QUEST_TURNED_IN` (moneyReward) | Quest income | V, QuestLog:1396 | Exact copper. |
| `TRADE_MONEY_CHANGED`, `TRADE_CLOSED` | Trade context | V, TradeInfo:67-92 | — |
| `TAXIMAP_OPENED` / `TAXIMAP_CLOSED` | Travel context | V, TaxiMapDocumentation:76, 70 | Ordering T29. |
| `TRAINER_SHOW` / `TRAINER_CLOSED` | Training context | V, TrainerDocumentation:63, 45 | Ordering T29. |
| `CHAT_MSG_LOOT` / `_MONEY` | Not used | V, ChatInfo:1813 | Text may be secret. |

### Platform

| API | Purpose | Status + source | Notes |
|---|---|---|---|
| `issecretvalue` | Secret guard | V, FrameScriptDocumentation:287 | Called directly. |
| `Settings.RegisterCanvasLayoutCategory`, `RegisterAddOnCategory`, `OpenToCategory` | Options page | V, Blizzard_Settings.lua:134-168 | In combat **U** (T14). |
| `SLASH_*` / `SlashCmdList` | `/coffers` | U (client globals) | — |
| `Bindings.xml` | Post next, Craft next, Toggle | Format V-src; auto-load **U** | T10. |
| `SetOverrideBindingClick` | Fallback bindings | V-src, InputButtonBinding.lua:28 | Set out of combat. |
| `AddonCompartmentFunc*` (.toc) | Minimap menu entry | V-src, AddonCompartment.lua:102-147 | T11. |
| `C_AddOns.IsAddOnLoaded`, `GetAddOnMetadata` | Detect DaylightUI, version | V, AddOnsDocumentation:322, 165 | — |
| `GetRealmName`, `GetNormalizedRealmName`, `GetRealmID`, `UnitFactionGroup`, `UnitClass`, `UnitName` | Keys | V (Connection:60-69, PlayerScript:651, Unit:1207, Unit:2489) | Forever may return empty realms (T1). |
| `TooltipDataProcessor.AddTooltipPostCall(Enum.TooltipDataType.Item, fn)`, `tooltip:GetItem()` | Tooltip lines | V-src, TooltipDataHandler.lua:177-209 | Runs forced-insecure. `tooltipData` fields **U** (T9). |
| `C_Item.GetItemInfo` / `GetItemInfoInstant` / `GetItemCount` / `RequestLoadItemDataByID` | Item data | V, ID:626, 658, 450, 1710 | Nil until cached. |
| `C_Container.GetContainerNumSlots` / `GetContainerItemInfo`, `BAG_UPDATE_DELAYED`, `BANKFRAME_OPENED` | Inventory | V, CD:313, 192, 677; BankDoc:398 | Bank types **U** (T12). |
| `Texture:SetGradient(orient, colorA, colorB)`, `CreateColor` | Gradients | V, SimpleTextureBase:438 | Two stops, H or V. |
| AnimationGroup Alpha / Translation; `AddMaskTexture` | Motion, corners | V, SimpleAnim*:10-396; SimpleTexture:10 | Our own mask art. |
| `HookScript`, `IsProtected`, `EnableMouse` | Parking | V, SimpleScriptRegion:365, 540, 73 | — |
| `InCombatLockdown` | Combat gate | V, RestrictedActions:45 | — |
| `UISpecialFrames` | Escape | V-src, UIParentPanelManager.lua:21, 1106 | Needs a global name. |
| `hooksecurefunc`, `C_Timer.After` | Hooks, timing | Standard; not in the generated docs | — |

### Professions

| API / event | Purpose | Status + source | Notes |
|---|---|---|---|
| `GetProfessions()` / `GetProfessionInfo(i)` | Profession list, ranks, spellOffset | V-src, CAM:4, 48 | T24 for closed professions. |
| `C_SpellBook.GetSpellBookItemInfo(offset+1, Player)` | Profession spellID | V-src, CAM:54 | For the spell buttons and tab gating. |
| `CanTradeSkillShowCraftingUI(tradeSkillSpellID)` | Which professions get a window | V, TSD:26-32; CAM:56 | Takes a **spellID**. T19. |
| `OpenTradeSkill(skillLineID)` | Probe only | V, TSD:1113-1119 | Takes a **skillLineID**. From a timer **U** (T16). We use the spell-cast route instead (BPT Templates:965). |
| `GetFilteredRecipeIDs` | Recipe list | V-src, BPT Professions.lua:847 | Obeys filters. `GetAllRecipeIDs` is **Absent** (probe only). |
| `GetRecipeInfo` (incl. `relativeDifficulty`, `favorite`, `categoryID`) | Cache rows, difficulty colour | V, TSD:638; TST:387-434 | Values filled on Forever: T22. |
| `GetRecipeSchematic(id, false)`, `GetRecipeOutputItemData` | Reagents, output | V, TSD:752, 686 | With profession closed **U** (T20). |
| `GetBaseProfessionInfo`, `GetProfessionInfoBySkillLineID` | Skill bars | V, TSD:129, 487 | — |
| `GetRecipeCooldown`, `GetCategoryInfo`, `GetCategories`, `GetRecipeLink`, `IsDataSourceChanging` | Cooldowns, categories, links, gate | V-src, BPT:1571, 259, RecipeList:53, PF:152 | Shapes **U** (T22). |
| `IsRecipeInSkillLine`, `GetCraftableCount`, `HasNoReagentCost`, `GetRecipeRequirements`, `GetRemainingRecasts` | Live state | V, TSD:1016, 171, 905, 737, 815 | — |
| `CraftRecipe(id, numCasts, ...)` | Craft | V, TSD:76-90 | Only recipeSpellID and numCasts are needed; reagents, recipeLevel, orderID and applyConcentration are nilable. One press per call (T17). |
| `CraftEnchant(id, numCasts, nil, itemTarget)`, `GetEnchantItems` | Enchant on a chosen item | V, TSD:62-73, 272 | itemTarget is an ItemLocation (T25). Replace prompts: `REPLACE_ENCHANT` (ID:1876). |
| `CloseTradeSkill` | Close | V, TSD:54 | Called by base OnHide. |
| `TRADE_SKILL_SHOW` / `_CLOSE` / `_LIST_UPDATE` / `_DATA_SOURCE_CHANGED`, `NEW_RECIPE_LEARNED`, `SKILL_LINES_CHANGED`, `UPDATE_TRADESKILL_CAST_STOPPED`, `TRADE_SKILL_ITEM_CRAFTED_RESULT`, `TRADE_SKILL_FAVORITES_CHANGED` | Scan triggers, run end | V, TSD:1251-1414 | `UPDATE_TRADESKILL_CAST_COMPLETE` and `StopRecipeRepeat` are **Absent**. |

**Features that depend on unverified calls:** full-scan timing (T5); parking that survives other panels and the BookPage (T2, T18); market and character keys (T1); duration hours (T7); key bindings (T10); the recipe list and offline reads (T20); cooldowns, categories and difficulty colours (T22); the enchant picker (T25); shopping-list batch search (T26); the real AH cut (T28); Travel and Training attribution (T29).

## 7. Rules we must respect

- **Blizzard policy.** No donation links, ads or "support me" text anywhere in game. Readable, unminified Lua. No realm load:
  - **Every AH query starts from a player action**: opening the AH, or pressing search, Full scan, refresh or "Search them all". No background timer ever re-queries.
  - `QueryOwnedAuctions` runs on AH open and on Refresh only. Undercut checks use those results, results already captured, and searches for our own items sent through the capped queue on AH open.
  - The queue obeys `IsThrottledMessageSystemReady` and our own ceiling of 60/min, under the 100/min limit.
  - Full scans are click-started and respect the cooldown. The browse-sweep fallback is click-started, capped, shows progress and can be cancelled.
  - No addon messages.
- **Secret values.** No decisions from combat data. Every value read from tooltips, loot, mail, merchant, container, recipe and profession calls passes `ns.IsSecret` before arithmetic, comparison or storage, including the money diff. We do not register `UNIT_SPELLCAST_*`; craft runs end on `UPDATE_TRADESKILL_CAST_STOPPED`. Chat loot text is never parsed.
- **Tooltip post-call.** Runs inside `ns.Guard`. Returns early in combat, or if the item link or ID is secret. Read-only, idempotent, no protected calls.
- **Taint.** Never assign Blizzard methods or globals. Parking and unparking happen only out of combat. Never call restricted functions from tooltip callbacks, events or timers.
- **Hardware events.** Buy, bid, post, confirm, cancel, craft, enchant, open-profession and mail take run from a real click or key press, **one call per press**. Queues are "next" buttons with labels that say so: Post next, Cancel next undercut, Repost next expired, Buy next, Craft next, Collect next. Nothing loops on its own. "Create all" is one `CraftRecipe(id, N)` press. List buttons ("Buy missing", the shopping list) only open the list at the AH; each buy is still a press.
- **Licensing.**
  - Never copy DaylightUI's or MapWise's code, art or text. Read them only to learn what to hook.
  - Never open DaylightEssentials or DaylightMogul (All Rights Reserved, including DaylightMogul's layouts).
  - Never edit another addon's files.
  - All art is Nick's or made fresh. A bundled font ships with its own licence.

## 8. Build plan, in large chunks

Three chunks. Each one is a whole, finished area, built in one go and handed over with one checklist. No chunk depends on a later one. Polish is part of every chunk: empty, loading and error states, tooltips on icon buttons, keyboard paths and contrast for every page the chunk builds. `/coffers probe` (chunk 1) prints most test dumps at once.

**Process, every chunk:**
- Re-read every edited function for syntax (no Lua toolchain): balanced `end`s, `then`/`do`, commas, `:` vs `.`, `.toc` order.
- Status is "built, not yet tested in game" until Nick reports back.
- Commit explicit paths only (never `git add -A`). Push the addon first, then commit `workspace: bump EmberSoul_Coffers to <hash>` and push the workspace with `--recurse-submodules=check`. Fast-forward only.
- If a test fails and its fallback changes what the player sees, stop and show Nick the options before building it.

### Chunk 1: Foundation, Welcome and the whole Auction House

**Goal:** a new player sets up the addon, then scans, browses, buys, sells with rules and manages auctions in our window, with prices in tooltips.

**Files:** `Core`, `Data`, `Theme`, `Inventory`, `Prices`, `Scan`, `UI/*`, `Tooltip`, `AH/*` (except shopping), `Setup/Welcome`, `Setup/Settings`, `Bindings.xml`, `.toc`, `LICENSE`, `README`, `.gitattributes`.

**Builds:**
- **Core:** ns, event hub, signals, `ns.Print`, `ns.Guard` and fail-safe, `ns.IsSecret`, combat queue, slash commands, probe, compartment entry.
- **Data:** saved variables, defaults, migration, read-only mode, pruning, keys.
- **Welcome:** colour scheme (EmberSoul / my class colour / make my own, live recolour, all characters or just this one, Ember or class buttons), who runs the AH window, your market (with Change). No prices or ledger are written before it is done.
- **Theme:** the brand tokens, the three colour schemes, custom stops, motion tokens, override API. The kit's emblem TGA tested in the title bar and AddOns list.
- **Window:** nav, status bar, saved position, Escape, fades. Widgets and line charts.
- **Inventory:** bag and bank snapshots.
- **Prices:** capture from any browse, search or scan result; usual price; ~sells per day. Cost basis from AH buys.
- **Scan:** full scan processed across frames, cooldown display, search queue.
- **Tooltip:** usual, lowest, ~per day, you own (bags, bank, alts), scan age.
- **AH takeover:** parking, owner setting, DaylightUI detection.
- **Browse and buy:** items one listing per press; commodities quote then confirm; the 120% second ask; bids.
- **Sell:** ready-made and custom rules (% and fixed amount undercut, floors except craft cost, below-floor and nobody-selling behaviour), plain-words sentence, live deposit, cut, Post next.
- **My auctions:** undercut detection, Cancel next undercut, alert, Repost next expired (for expired items back in your bags).
- **Settings canvas:** owners, tooltip lines, alerts.

**Tests:** T1-T15.

**What to try in game:**
1. Delete the saved variables and log in. Welcome runs; try each colour scheme and watch the setup window recolour, then pick one, the AH owner and a market. The market shows in the sidebar.
2. `/reload` with nothing open: no errors. The compartment entry, `/coffers` and the key toggle the window. Escape closes it. Position is kept.
3. Log in on a second class: with "My class colour" the highlight follows the class and buttons stay ember (then try class buttons); with EmberSoul nothing changes. Check the emblem is sharp in the title bar and the AddOns list.
4. `/coffers probe`. Paste the output.
5. Visit an auctioneer. Our window opens; Blizzard's is invisible and unclickable. Open the character pane and spellbook, press Escape, walk away. The AH closes cleanly with nothing stuck.
6. Full scan: progress, item count, next-scan timer. Try again at once, and after 15 min. Then `/reload` and note the time (T13).
7. Browse: search, the four filters, categories, Deals only. Detail chart, sells/day, you own. Check the empty state with no results.
8. Buy one cheap item (item and commodity if both exist). Buy above 120% (two asks). Place a bid.
9. Sell: apply each ready-made rule. Make a rule with a fixed 2s undercut and one with 5%. Read the sentences. Check an item nobody is selling and one with no price data (Needs a price). The deposit matches Blizzard's. Post 3 items with the Post next key.
10. Undercut yourself from an alt; watch the alert. Cancel next undercut shows the cost. Repost an expired item from your bags.
11. Open the bank, close it, hover an item: "You own" lists the bank. Tooltip lines appear in bags, chat links and the AH, and none appear in combat.
12. Open Settings from the AddOns list, also in combat.
13. Switch the AH owner to Blizzard: its window returns with our scan bar. If DaylightUI_AuctionHouse is on, check the message.
14. `/coffers probe fail`: one chat line; Blizzard's AH works.

### Chunk 2: Professions and crafting

**Goal:** a recipe browser across alts, crafting profit, our profession window with Craft next, and the shopping list tied to the AH.

**Files:** `Craft/*`, `AH/Shopping`, additions to `Tooltip`, `AH/Rules`, `AH/Browse`.

**Builds:**
- **Recipe cache:** on `TRADE_SKILL_LIST_UPDATE` once `IsDataSourceChanging()` is false, deferred and spread over frames. Filters reset to show learned recipes first. Refreshed on `NEW_RECIPE_LEARNED`, `SKILL_LINES_CHANGED` and favourite changes. Skill bars per character.
- **ProfessionsFrame takeover:** OnShow parking, BookPage handling, owner chooser, DaylightUI Craft detection (from its `API.md`), secure Open <profession> buttons, "Use the game's own profession window" button (flips `owners.prof`, says "Switch back in Settings").
- **Compact profession window** and Full window link.
- **Recipes page:** categories, Can make / Skill-ups / Profitable / Favourites filters, difficulty colours, cooldowns, alts read-only.
- **What to make:** reagent price = min(AH usual, vendor price seen, own craft cost one level deep). Missing reagents across bags, banks and alts. Add to shopping list, Buy missing.
- **Queue and Craft next:** pops on `UPDATE_TRADESKILL_CAST_STOPPED` with `GetRemainingRecasts() == 0`, then lights the next item for the next press. Other-profession items show Open <profession>. Create all / One at a time.
- **Enchants:** "Put it on" picker (equipped slot or a bag item) → `CraftEnchant(id, n, nil, itemLocation)` from the press. The game's replace-enchant confirm stays.
- **Shopping list at the AH:** Browse panel, "Search them all" via `SearchForItemKeys` or the queue, Buy next.
- **Craft-aware pieces:** Sell's craft-cost floor and Crafter's margin rule; tooltip "Used in N of your recipes"; crafted output booked to cost basis.

**Tests:** T16-T26.

**What to try in game:**
1. Open each profession: our window replaces the game's. Try First Aid, Cooking, Mining, Fishing, and Herbalism (no tab expected).
2. Press the Professions key with nothing open (BookPage): our Recipes page shows. Open a profession from our button, close it, reopen the frame (it re-casts the last one).
3. Change professions with our buttons, in and out of combat.
4. Recipes on an alt that opened its profession once: read-only, cooldowns count down.
5. Filters: Skill-ups on a recipe that gives a point, Can make, Profitable, Favourites. Colours match the game's.
6. What to make: toggle filters. Check one recipe's profit by hand.
7. Queue 3 recipes across 2 professions. Craft next by key. Move to interrupt, then resume. Create all once.
8. Enchant once on an equipped item and once on a bag item.
9. Shopping list: Search them all, then Buy next at the AH.
10. Sell with the Crafter's margin rule. Hover a reagent: "Used in" line.
11. "Use the game's own profession window", then switch back in Settings. Full window from the compact window.
12. Switch the professions owner to Blizzard and DaylightUI: windows come back and the cache keeps updating.

### Chunk 3: Gold, mailbox, insights, overview, appearance and release

**Goal:** every copper in or out is booked and explained, gold and prices are charted, the look is the player's, and the addon is ready to publish.

**Files:** `Gold/*`, `Overview`, `Look/*`, Welcome's look step linked to Appearance, `README`, `CurseForge.md`.

**Builds:**
- **Attribution engine:** `lastMoney` diff on `PLAYER_MONEY`, tagged in priority: (1) active AH action; (2) mail take, invoice parsed first; (3) merchant (sale / buy / repair); (4) taxi map open (Travel); (5) trainer open (Training); (6) quest (`moneyReward` match); (7) loot; (8) trade; (9) Other.
- **Offline gap** booked as "Not seen", so the ledger stays Balanced.
- **Mailbox helper:** Collect next / Gold next, one letter per press, skipping COD, GM and failed items, stopping when bags are full. Mail waiting per character. My auctions' "Collect from mailbox" link and expired-from-mail reposting switch on.
- **Real AH cut** measured from invoices (sets `ahCutMeasured`).
- **Ledger page, Insights** (history, at a glance, You line, day-of-week, best earners, storage estimate) and **Overview** with all cards.
- **Tooltip advisor** (Nick, 2026-12-14; see decision 14). New tooltip lines, each on by default and each switchable in Settings > Tooltip lines:
  - **Suggestion**: one line with a short reason. *Vendor this*, *Sell on the AH*, *Disenchant* (only when this character or an alt has Enchanting high enough), *Keep for crafting* (used in your recipes), or *Hold* (the AH price is well below usual right now).
  - **Vendor price**: what a vendor pays for one and for your stack, plus the vendor's buy price when a merchant we have seen sells it.
  - **Disenchant value**: the expected value of what it disenchants into at usual AH prices, and the Enchanting skill needed. Under it, **what it disenchants into**: one line per material with its chance and average count (e.g. "75% Vision Dust ×1.5"), each priced at its usual AH price (Nick's example screenshot, 2026-12-14). Forever's skill requirement may differ from the original game (his example reads "requires skill 1"), so the skill comes from our table and is checked in T33.
  - **How much data**: the usual price line also says how many times we have seen the item ("seen 1,024").
  - **Deposit and stack size**: the 24-hour deposit for one and for your stack, and the item's stack size.
  - **Sell or vendor**: Sell on the AH only when it beats the vendor by the player's margin, set as a percentage (default 20%) or a fixed amount. That is after the AH cut and the deposit you'd lose if it doesn't sell, and only when it actually sells (~sells per day). Otherwise Vendor.
  - **Disenchant outcomes** come from our own table, by item quality, item level and type (armour or weapon): dust, essences and shards with their chances. It is written fresh from the game's known rules, not copied from another addon, and checked in game (T33). Values use the usual AH price of each material.
  - Never shown for soulbound items where it doesn't apply (no AH suggestion for bound items; vendor and disenchant still apply). Nothing is read in combat if it could be secret (T9).
- **Appearance page:** every control, live preview, Replay. Look profiles per character with copy and reset. Import / Share: a plain-text string from our own short serializer, version-tagged and validated.
- **Release prep:** theme API in the README, version bump, player-facing changelog, `CurseForge.md`. Zip at the workspace top level with `EmberSoul_Coffers/` inside, forward-slash names, game files only (no `.git`, `.gitattributes`, `README.md`, `CurseForge.md`); check the entry list.

**Tests:** T27-T31, final T13.

**What to try in game:**
1. Loot gold, sell to a vendor, buy, repair, take a flight, train a skill, turn in a quest, trade gold. Each row has the right source (flight = Travel, training = Training).
2. Take mail from a player, and AH sales (a stack and a single). Amounts match the invoice; the AH cut setting updates.
3. Collect next through 20+ letters including a COD one; fill your bags mid-way; then Gold next.
4. Log out, play an alt, come back: Balanced still holds.
5. Overview and Ledger for All and each character, ranges 7D-All. Every Best moves card.
6. Insights for 3 items: hover, read the pattern line.
7. Every colour scheme on several classes (include Priest and Rogue for contrast), a custom gradient, each motion level, every corner, scale 80-130%. Different looks on two characters; share one and import on a third.
8. Every page on a new character (no data) and with full data.
9. Final `/reload` and login timing. Paste any BugSack errors.

## 9. Open in-game tests

| # | Chunk | Test | If it fails |
|---|---|---|---|
| T1 | 1 | What realm and faction APIs return; is the AH shared across factions and realms? | Market from Welcome; add faction to the key if per-faction. |
| T2 | 1 | `AuctionHouseFrame:IsProtected()`. Parking vs Escape and other panels; do parked children take clicks; does the panel manager move it back? | Stop and show Nick the options (e.g. a side panel beside Blizzard's window). |
| T3 | 1 | PostItem, PlaceBid, CancelAuction from a press vs a timer. | Already one press per call. |
| T4 | 1 | Are any items commodities? | Commodity branch stays dormant behind a check. |
| T5 | 1 | ReplicateItems cooldown, count, `hasAllInfo`, events per frame. | Click-started browse sweep plus passive capture. |
| T6 | 1 | Throttle under a burst; QUEUED / DROPPED. | Our cap drops to 30/min. |
| T7 | 1 | Duration labels and hours, deposit scaling, `SupportsCopperValues`. | Labels from globals; round to silver. |
| T8 | 1 | Browse page size. | Page with `RequestMoreBrowseResults`. |
| T9 | 1 | `tooltipData` fields; secrets in combat. | Use `tooltip:GetItem()`; skip in combat. |
| T10 | 1 | `Bindings.xml` auto-load; key press counts for restricted calls; named-button clicks. | `SetOverrideBindingClick`, set out of combat. |
| T11 | 1 | Compartment entry and click arguments. | Slash and Settings only. |
| T12 | 1 | Bank types (`C_Bank.FetchViewableBankTypes`), `GetItemCount` flags. | Bags plus the character bank when open. |
| T13 | 1, 3 | SavedVariables size vs login and reload time after a full scan. | 60-day daily window; tighter item expiry. |
| T14 | 1 | `Settings.OpenToCategory` in combat. | Open our window instead in combat. |
| T15 | 1 | `SetGradient` with `CreateColor` and alpha; masks on gradients. | Flat colour plus an accent bar; square corners. |
| T16 | 2 | `OpenTradeSkill` from a click, timer, slash. | Secure spell buttons only (already the design). |
| T17 | 2 | `CraftRecipe` for B while the form shows A; from an event. | Craft next lights the button and waits for a press (already the design). |
| T18 | 2 | `ProfessionsFrame:IsProtected()`; parking vs `TRADE_SKILL_CLOSE`, Escape, BookPage with no trade skill, recast on reopen (CAM:91-108), `HideUIPanel` (CAM:132). | Park out of combat only; if it still breaks, stop and show Nick the options. |
| T19 | 2 | Which professions pass `CanTradeSkillShowCraftingUI` (CAM:42-62); does gathering fire SHOW? | Tabs only for those that pass. |
| T20 | 2 | Recipe reads with the profession closed; `GetFilteredRecipeIDs` scope; `GetAllRecipeIDs` at runtime. | Cache only while open, filters reset first. |
| T21 | 2 | Crafting in combat; how a repeat cancels; `GetRemainingRecasts`; CAST_STOPPED on every ending. | Craft disabled in combat; run ends on CAST_STOPPED alone. |
| T22 | 2 | Shapes of `GetCategoryInfo`, `GetCategories`, `GetRecipeLink`, `GetRecipeCooldown`, crafted-result fields; `relativeDifficulty` values. | pcall plus type checks; no colour if difficulty is missing; count output by bag diff. |
| T23 | 2 | Quality, concentration, salvage fields filled? | Ignore them. |
| T24 | 2 | `GetProfessionInfo` for closed professions; secret? | Capture skill on `TRADE_SKILL_SHOW` only. |
| T25 | 2 | `CraftEnchant` with an equipped vs a bag ItemLocation. | No target: the game's targeting cursor. |
| T26 | 2 | Which event `SearchForItemKeys` fires. | One item at a time through the queue. |
| T27 | 3 | One take per press; first take right after `MAIL_SHOW`; minimum gap. | Wait for `MAIL_INBOX_UPDATE` before enabling the button. |
| T28 | 3 | Invoice values (stack, single, commodity); does `GetInboxText` mark read; real AH cut. | Book by money delta with the subject; cut stays "estimated". |
| T29 | 3 | `PLAYER_MONEY` order vs quest, loot, merchant, mail, taxi and trainer events. | A 0.5 s context window after each event, else Other. |
| T30 | 3 | Loot chat or `GetLootSlotInfo` values secret in combat? | Loot context from the loot window only. |
| T31 | 3 | Legacy mail, loot and repair signatures match the call sites. | Type checks per return. |
| T33 | 3 | Disenchant outcomes on Forever match our table (a few greens and blues at different levels; one weapon, one armour). | Mark the line "estimated" and correct the table from results. |
| T34 | 3 | Enchanting skill and which characters can disenchant an item (`GetProfessionInfo`, saved skill per character). | Suggest disenchant from the saved skill only, refreshed when the profession is read. |
| T35 | 3 | Vendor buy prices seen at merchants (`GetMerchantItemInfo`) for the "sold by" line. | Show only vendor sell price. |
| T32 | 1 | Cinzel and Inter (variable TTFs) load with `SetFont` and render at the expected weight; emblem PNG and TGA both load. | Game font via the fallback; PNG only. |

## 10. Risks

| Risk | Mitigation |
|---|---|
| Parking breaks or taints: a panel or Escape closes the AH, an invisible frame catches clicks, the BookPage state is missed. | Out-of-combat only; alpha and mouse re-applied on Show; OnShow hook for professions; fail-safe hands both windows back; T2 and T18 early in their chunks. |
| `HasRestrictions` means more than "needs a press". | Restricted calls run directly in our button handlers only. T3 early. |
| Full scan freezes the client or is rarer than 15 min. | Rows processed over frames; click-started sweep and passive capture. |
| SavedVariables grow until login slows. | Compact rows, weekly folding, expiry; T13 after the first full scan. |
| Realm APIs are empty, so keys collide. | Market chosen in Welcome before any write. |
| Sells per day and usual price mislead. | "~", medians, minimum point counts, hidden when thin. |
| Commodity path untestable if Forever has none. | Small, dormant branch. |
| Two addons park the same window. | We never park while DaylightUI's module is on; one chat line. |
| Big chunks mean long checklists. | Probe command; one checklist per chunk; fail-safe protects the game UI. |
| One-press mail collecting is slower than the mockup's one click. | Clear "Collect next" button and key; §11 decision 8. |
| A newer saved table meets older code. | Read-only mode. |
| Taint from tooltip post-calls. | Guarded, read-only, idempotent, skipped in combat or on secrets. |
| Licence drift from reading DaylightUI Craft. | Read to learn hooks only; our own design, names, text and art. |

## 11. Decisions (settled)

Nick accepted every recommended default below on 2026-12-10. Build to the recommendation in each item.

1. **Short slash alias.** Recommended: `/cof`.
2. **Public API global** (for now it is used alongside Nick's own EmberSoul UI; compatibility patches for other people's UIs may come later, so it stays general, not EmberSoul-only) `EmberSoulCoffersAPI` (theme get / override, read-only usual price, signals) for the suite and the DaylightUI skin. Recommended: yes, one table with a documented, stable surface. It is the only way another addon can restyle us without patching.
3. **Gradient direction.** `SetGradient` only does horizontal or vertical. Recommended: 4 directions (→ ← ↓ ↑) instead of a free angle.
4. **Font.** Following the brand kit: Cinzel for headings and Inter for everything else, both shipped with their OFL licence files, with "Game font" as an option. (Updated 2026-12-10 for the brand kit.)
11. **Default colour scheme.** First run asks (Nick, 2026-12-10). The option selected when it opens is EmberSoul.
5. **What a failure turns off.** The house pattern turns the whole addon off. Recommended: keep the house pattern. Alternative (a deviation from CLAUDE.md): only the failing module turns off, so the ledger keeps recording. Either way both host windows are always handed back first.
6. **Default owner** with nothing else installed. Recommended: EmberSoul Coffers for the AH and professions. With DaylightUI's module on, ask in Welcome.
7. **History retention.** Recommended: 90 days daily, then weekly for 2 years.
8. **Mail collecting.** The mockup says "One click starts it". Recommended for v1: Collect next / Gold next, one letter per press (a key can be bound). Alternative: after T27, if Nick wants it, test whether one click can start a paced chain like Blizzard's own Open All, and decide then.
9. **Label changes from the mockup.** "Start posting" becomes Post next, "Repost expired" becomes Repost next expired, "Buy all on the AH" becomes "Shop at the AH" (opens the list; each buy is a press). Recommended: accept.
10. **AH cut before it is measured.** Recommended: 5%, labelled "estimated" until chunk 3 measures it.
12. **Settings live in our window** (Nick, 2026-12-10, after testing chunk 1). A Settings page in the window nav; the title-bar gear, the AddOns-menu right-click and `/coffers settings` open it. The Options > AddOns entry stays as a short card with an "Open settings" button. The panel builds into any parent frame, and `EmberSoulCoffersAPI.Settings` (BuildInto, SetOpener, HideBlizzardEntry) lets a UI suite host it. Look controls move to the Appearance page in chunk 3.
14. **Tooltip advisor** (Nick, 2026-12-14). Suggestion, vendor price, disenchant value, and deposit and stack-size lines, all on by default and each switchable in Settings. Disenchant is suggested only when one of the player's characters can disenchant it. Sell-or-vendor uses a margin the player sets as a percentage or a fixed amount (default 20%), after the cut and the risked deposit, and only for items that sell.
15. **Sell rules reach** (Nick, 2026-12-11, built in 0.2.1). An item's own rule, else its item type's rule, else a default rule; all changeable in Settings and from Sell.
16. **Reading professions** (in game, 2026-12-14). `OpenTradeSkill` works only from a hardware event, so recipes are read out of sight when the player clicks into Crafting or presses Read my professions, one profession per press, with a visible "Reading" note. It also works beside the auction house when the frame fits.
13. **Rounded corners** (Nick, 2026-12-10). Shapes are drawn from our own corner art in `Media/Shapes` (made fresh, not brand art), with Sharp / Soft / Round radius tokens a UI addon can override. Square corners are no longer an accepted fallback.

<!-- skipped: (1) Issue on profession cites: kept citations to the base Blizzard_ProfessionsFrame.lua (PF) where Camelot does not override, because Blizzard_Professions.toc:20 loads that file unconditionally on Forever; only the XML is Camelot-only. (2) Issue on CraftRecipe arity: TSD:76-90 shows numCasts defaults to 1 and every later argument is nilable, so CraftRecipe(id, n) is verified; adopted only the skillLineID vs spellID split and the spell-cast route. (3) Issue on ns.IsSecret falling back to false if issecretvalue is absent: rejected, issecretvalue is in the generated docs (FrameScriptDocumentation.lua:287), and a silent fallback would pass secrets through. (4) Issue on making the side-panel fallback the default before T2/T18: rejected, it is not in the approved mockup; failures now stop and go to Nick instead. (5) Paced mail chain gated on a test: not kept as a v1 path; offered as decision 8 instead. -->
