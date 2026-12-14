# EmberSoul Coffers: internal contract, chunk 3 (Gold, mailbox, insights, overview, appearance, advisor)

The only shared spec for the four chunk-3 builders and the integrator. The plan is
`C:/Bruhalla-Forge/docs/EmberSoul_Coffers-plan.md` (sections 2, 3, 4, 5, 6 "Mail, money...", 8 "Chunk 3",
9 T27-T35, 11 decisions 8, 10, 12, 14). Addon: `C:/Bruhalla-Forge/EmberSoul_Coffers`, 0.2.6 -> **0.3.0**.
Where this document and code already written disagree, the code wins: read the function you call
(file:line refs below are for 0.2.6).

**Hard rules.** Never open, read, grep or list `Custom Map Skin/DaylightEssentials` or anything named
DaylightMogul. Never copy code, art or text from any reference addon or from Blizzard (API names and
built-in texture paths at runtime only). Write only the files you own (section 1). No git writes.
Verify every API in `_ref/wow-ui-source/Interface/AddOns/Blizzard_APIDocumentationGenerated`, then the
Forever UI source (`Blizzard_*/Camelot/` overrides first), then warcraft.wiki.gg; anything not found
is behind `pcall` / type checks and marked `-- UNVERIFIED (Tnn)`. Client: Forever 1.60.1, build 71346,
Interface 16001, Mainline 12.1.5 family, Midnight secret values, Lua 5.1.

---

## 1. Ownership and load order

| Builder | Writes | Must provide |
|---|---|---|
| **gold** | `Gold/Ledger.lua` (new), `Gold/Mail.lua` (new); the one-line hook calls in section 6 (in `AH/Browse.lua`, `AH/MyAuctions.lua` only) | `ns.Ledger`, `ns.Mail`, mailbox helper panel, Collect next / Gold next key buttons, measured AH cut, `Mail.BuildSettingsCard`, probes `ledger`, `mail` |
| **pages** | `Overview.lua` (new), `Gold/LedgerPage.lua` (new), `Gold/Insights.lua` (new); **additive** helpers in `UI/Charts.lua` | pages `overview`, `ledger`, `insights`, nav group `gold`, `ns.LedgerPage`, `ns.Overview`, `ns.Insights`, slash `ledger`, probes `overview`, `insights` |
| **look** | `Look/Share.lua` (new), `Look/Appearance.lua` (new), `Theme.lua`, `Setup/Welcome.lua` | page `appearance`, `ns.Look`, `ns.Look.Share`, `Look.BuildSettingsCard`, slash `look`, Theme wash/edge helpers, probe `look` |
| **tips** | `Disenchant.lua` (new), `Tooltip.lua` | `ns.Disenchant`, the advisor lines, `Tooltip.LINES`, `Tooltip.Advice`, `Tooltip.Deposit`, `Tooltip.BuildSettingsCard`, probes `disenchant`, `advisor` |
| **integrator** (after the four) | `Data.lua`, `EmberSoul_Coffers.toc`, `Core.lua`, `Setup/Settings.lua`, `UI/Window.lua`, plus two small additions: `Prices.lua` (seen counter, 3.3) and `Bindings.xml` (two bindings, 9) | section 3.3, 5, 7.3, 8, 9 |

`AH/Sell.lua`, `AH/Rules.lua`, `AH/Shopping.lua`: **no edits this chunk** (the Ledger hears Sell's
existing `SellPosted`; Shopping buys go through Browse; Rules already reads `ahCutPct` live).
`README.md`, `CurseForge.md`, the changelog and the zip are the parent's, after integration.

**`.toc` order** (integrator writes it; `Look/Share.lua` moves before `Appearance.lua` so Appearance
can keep a local to it):
`Core` `Data` `Theme` `Inventory` `Prices` **`Disenchant`** `Scan` `UI\Widgets` `UI\Charts` `UI\Window`
`Tooltip` `AH\Takeover` `AH\Browse` `AH\Shopping` `AH\Rules` `AH\Sell` `AH\MyAuctions` `Craft\Recipes`
`Craft\Takeover` `Craft\Queue` `Craft\WhatToMake` `Craft\RecipesPage` `Craft\ProfessionWindow`
**`Gold\Ledger` `Gold\Mail` `Gold\LedgerPage` `Gold\Insights` `Overview` `Look\Share` `Look\Appearance`**
`Setup\Welcome` `Setup\Settings`. `## Version: 0.3.0`.

Anything that loads earlier than the module it uses (Tooltip -> Disenchant is fine; Disenchant ->
`ns.Craft.Recipes`, Overview -> `ns.Mail` are not) looks the other module up **at call time**
(`local L = ns.Ledger; if L and type(L.Totals) == "function" then ... end`), never caches it at load.

## 2. Conventions (all builders)

- Every file starts `local ADDON, ns = ...` and makes its table defensively: `ns.Ledger = ns.Ledger or {}`
  (Core will list it too, 3.3, but you cannot rely on that while building). Never replace a module table.
- No new globals except the two key-button names in section 9. Never assign a Blizzard global or
  frame method; `ns.HookSecure` / `ns.HookScript` (Core.lua:202, 212) only.
- Everything runs guarded: events `ns.On(event, fn, where)` (Core.lua:268), signals `ns.Listen(signal, fn, where)`
  (Core.lua:331), `ns.Fire(signal, ...)` (Core.lua:368), timers `ns.After` / `ns.NewTimer` /
  `ns.Debounce(key, s, fn, where)` (Core.lua:385-408), heavy loops `ns.Spread` / `ns.SpreadPairs`
  (Core.lua:412, 436), scripts `UI.Script(frame, name, fn, where)` (Widgets.lua:28). Protected work:
  `ns.AfterCombat(fn, key, where)` (Core.lua:242). Never register `COMBAT_LOG_EVENT*` or `UNIT_SPELLCAST_*`.
- Secrets: `ns.IsSecret(v)` / `ns.AnySecret(...)` (Core.lua:62, 67) before any arithmetic, comparison or
  storage; a secret value drops that row. Money is **integer copper** everywhere (`math.floor`).
- Saved data: settings through `Data.Get(path)` / `Data.Set(path, value)` (Data.lua:388, 397; Set fires
  `SettingsChanged`). Other saved tables: write only the keys section 5 gives you, only when
  `Data.CanWrite()` (Data.lua:298), through `Data.Char(true)` (Data.lua:348) / `Data.db`. Defaults are
  the integrator's (`Data.DEFAULTS`); read with fallbacks (`Data.Get("advisor.pct") or 20`).
- UI: build from `ns.UI` (UI/Widgets.lua: Text 620, FitTextHeight 642, Label 659, Panel 738, Button 856,
  IconButton 915, KeyButton 957, Chip 989, Segmented 1032, OptionGroup 1215, Check 1269, Input 1326,
  FormatMoney 1415, Money 1450, MoneyInput 1469, Pill 1542, ProgressBar 1577, ItemIcon 1614, Stepper
  1671, ScrollList 1757, PlaceColumns 2154, HeaderRow 2177, Dropdown 2505, Empty 2559, FadeIn 2599,
  Enter 2689, AttachTooltip 541, TruncTooltip 572) and `ns.Theme` tokens; anything you paint yourself
  goes through `Theme.Register(obj, paint)` (Theme.lua:292) so it repaints on `ThemeChanged`. Headings
  Cinzel / body Inter via roles (`Theme.ApplyFont`, Theme.lua:456). Rounded corners only via
  `UI.Backdrop` / `UI.RoundRect` / `UI.Panel`. Icon-only buttons get a tooltip. Text must fit: measure
  (`GetUnboundedStringWidth`, `UI.FitTextHeight`), no overlaps at the 940 x 600 minimum window.
  Frame fields we add start with `es`.
- Player text: plain, short, British-neutral simple English. Chat only through `ns.Print`, one line.
- Restricted calls (`TakeInboxMoney` / `TakeInboxItem` treated as restricted, AH buys, posts) only
  synchronously inside our own OnClick or a key press of our key button, **one call per press**.
- No per-frame work; debounce signal storms (0.2-0.5 s); cache derived numbers and drop caches on the
  signal that changes them. Probe sections are read-only.
- After editing: re-read every edited function for syntax, then run
  `node C:/Users/nickt/AppData/Local/Temp/claude/s/885818604216/scratchpad/luaparse51.js <files>` until
  `ok` with no new `globalWrites`.

## 3. Modules and public functions

### 3.1 `ns.Ledger` (gold, Gold/Ledger.lua)

Attribution engine (plan 8 "Chunk 3"). `lastMoney` = `chars[me].money`; every `PLAYER_MONEY`
(CurrencyInfoDocumentation.lua:635, no payload) diffs `GetMoney()` (PlayerScriptDocumentation.lua:642)
against it, books the delta to one source, stores the new money. Priority for a delta:
1. a pending **Expect** (section 6, and Mail's own) whose direction matches, oldest first;
2. mail take (Mail calls Expect before each take);
3. merchant open (`MERCHANT_SHOW`..`MERCHANT_CLOSED` + 0.5 s): out equal to the drop in
   `GetRepairAllCost()` -> `repair`, other out -> `vendorBuy`, in -> `vendorSale`;
4. taxi map open (`TAXIMAP_OPENED`..`CLOSED` + 2 s) out -> `travel`;
5. trainer open (`TRAINER_SHOW`..`CLOSED` + 0.5 s) out -> `training`;
6. `QUEST_TURNED_IN` moneyReward equal to the delta within 2 s -> `quest`;
7. loot window (`LOOT_OPENED`..`LOOT_CLOSED` + 0.5 s) in -> `loot`;
8. trade (`TRADE_SHOW`..`TRADE_CLOSED` + 1 s) -> `trade`;
9. AH open with no Expect: an AH event within 2 s decides (`AUCTION_HOUSE_AUCTION_CREATED` ->
   `ahDeposit`, `AUCTION_HOUSE_PURCHASE_COMPLETED` / `COMMODITY_PURCHASED` -> `ahBuy`,
   `AUCTION_CANCELED` -> `ahCancel`) - this covers Blizzard's or DaylightUI's own AH window;
10. `other`.
Windows are UNVERIFIED (T29): if `PLAYER_MONEY` arrives before the context event, hold an unbooked
delta for up to 0.5 s and book it when the event comes, else to the context open at the time, else
`other`. Login: on `PLAYER_ENTERING_WORLD` with `isInitialLogin` (and on `SetupDone`), a difference
between `GetMoney()` and the saved `money` is booked as `notSeen`; with no saved money, set
`ledger.start` instead (5.1). Nothing is booked unless `Data.CanWrite()`; nothing is booked from a
secret value.

Sources (`Ledger.SOURCES`, this order; `dir` says where pages list them):

| key | label | dir | key | label | dir |
|---|---|---|---|---|---|
| `ahSale` | AH sales | in | `ahBuy` | AH buys | out |
| `vendorSale` | Vendor sales | in | `ahDeposit` | AH deposits | out |
| `loot` | Loot | in | `ahCancel` | AH cancel fees | out |
| `quest` | Quests | in | `vendorBuy` | Vendor buys | out |
| `mailPlayer` | Mail from players | both | `repair` | Repairs | out |
| `mailOther` | Other mail | in | `travel` | Travel | out |
| `ahRefund` | AH refunds (outbid) | in | `training` | Training | out |
| `trade` | Trades | both | `notSeen` | Not seen | both |
| | | | `other` | Other | both |

`mailOther` and `ahRefund` are added to the plan's list (money letters that are neither a player's
nor a sale invoice; outbid bids coming back).

Public functions (read-only ones never write; `charKey` nil = every character on this market,
`Data.CharsOnMarket()`, 3.3):

| Function | Returns |
|---|---|
| `Ledger.SOURCES` | array `{ { key, label, dir = "in"\|"out"\|"both" }, ... }` (table above, left column first) |
| `Ledger.SourceLabel(key)` | label, or "Other" |
| `Ledger.Expect(source, info)` | nothing. `info = { copper = n\|nil (expected size, unsigned), itemID, qty, detail = text, ttl = seconds (default 10) }`. Any field may be nil. Never errors on bad input (type checks, returns). |
| `Ledger.IsTracking()` | true when booking is on (CanWrite and start set) |
| `Ledger.Money(charKey)` | copper or nil (me: live `GetMoney()`; alts: saved `money`) |
| `Ledger.TotalMoney(charKey)` | copper (sum over the filter; 0 when nothing known) |
| `Ledger.OnMarket(charKey)` | copper: sum of `buyout * qty` of `status == "active"` rows in `chars[k].auctions.list` (written by MyAuctions; read-only) |
| `Ledger.Totals(charKey, days)` | `{ inn, out, net, bySource = { [src] = { inn, out } } }` over the last `days` days including today (`days` nil = all) |
| `Ledger.DayPoints(charKey, days)` | array oldest first, one per day in range: `{ x = day, inn, out, net }` (zeros on days with no entries) |
| `Ledger.Series(charKey, days)` | array oldest first `{ x = day, gold = copper\|nil }`: end-of-day balance, worked back from today's money minus later nets; nil before tracking began for every filtered character. `days` nil = since the earliest `start` |
| `Ledger.Recent(charKey, limit, filter)` | array newest first `{ t, source, copper (signed), detail, itemID, qty, charKey }`; `filter` nil/"all", "in", "out", or a source key; `limit` default 50, max 1000 |
| `Ledger.Balance(charKey)` | `{ ok = bool, expected, actual, diff }` for one character: `start.money + sum(inn - out)` vs money. nil when not tracked |
| `Ledger.CopyText(charKey, days, filter)` | plain text (no colour codes), one entry per line, newest first, with a totals line |

Day numbers are `Data.Day(t)` (Data.lua:463).

### 3.2 `ns.Mail` (gold, Gold/Mail.lua)

Mailbox helper (plan 2 "Mailbox", decision 8). Mail APIs: `C_Mail.HasInboxMoney`, `IsCommandPending`,
`CanCheckInbox` (MailInfoDocumentation.lua:11-60), events `MAIL_SHOW` / `MAIL_CLOSED` /
`MAIL_INBOX_UPDATE` / `MAIL_FAILED` / `MAIL_SUCCESS` (MailInfoDocumentation.lua:93-152); legacy
`GetInboxNumItems`, `GetInboxHeaderInfo`, `GetInboxText`, `GetInboxInvoiceInfo`, `TakeInboxMoney`,
`TakeInboxItem` confirmed by use in `Blizzard_MailFrame/MailFrame.lua` (317, 340, 781-836, 1650-1653).
- Helper panel: our own frame anchored beside `MailFrame` (load timing: `Blizzard_MailFrame` may be
  load-on-demand; anchor on `MAIL_SHOW` when `MailFrame` exists). Letters, gold waiting, groups
  (AH sales, bought, expired, from players, COD skipped), progress, **Collect next** and **Gold next**.
  Shown only when `settings.mail.panel ~= false`.
- One take per press. Collect next: next letter's money (if any), else its next item. Gold next:
  money only. Skip COD (`CODAmount > 0`) and GM letters (`isGM`), letters that failed this visit, and
  items when bags are full (`C_Container.GetContainerNumFreeSlots`, ContainerDocumentation.lua:297;
  say so in one line). Press disabled while `C_Mail.IsCommandPending()`; enabled again on
  `MAIL_INBOX_UPDATE` / `MAIL_SUCCESS` / `MAIL_FAILED` (T27). Taking a stranger's money may raise the
  game's secure-transfer confirm (`Blizzard_SecureTransferUI`): the press does nothing more and the
  panel says "Confirm in the game's window" (UNVERIFIED T37).
- Before each `TakeInboxMoney`: `ns.Ledger.Expect(src, { copper = money, detail, itemID, qty, ttl = 5 })`.
  `src`: seller invoice (`GetInboxText` 5th return true and `GetInboxInvoiceInfo` invoiceType
  "seller") -> `ahSale` (detail = itemName, itemID resolved from `chars[me].auctions.list` names, else
  `C_Item.GetItemInfoInstant(itemName)`, qty = invoice count); non-invoice letter from a player
  (`canReply`) -> `mailPlayer`; any other money letter -> `ahRefund` if the subject/sender matches an
  AH letter seen with an invoice this session, else `mailOther`.
- **Measured AH cut** (T28): from a seller invoice with `bid >= 100`,
  `pct = floor(consignment * 100 / bid + 0.5)`, kept to 1-50; if it differs from
  `Data.Get("ahCutPct")` -> `Data.Set("ahCutPct", pct)`; then `Data.Set("ahCutMeasured", true)` once.
  Whole percent only (other files format it with `%d` / `%s`).
- Mail waiting: on `MAIL_INBOX_UPDATE` (debounced 0.3 s) writes `chars[me].mailWaiting` (5.1).
- Status bar: `ns.Window.SetStatus("mail", "Mailbox · 12 letters · 45g waiting", "highlight", 25)` while
  the mailbox is open; `SetStatus("mail", nil)` on close.

| Function | Returns / does |
|---|---|
| `Mail.Open()` | mailbox open: shows the helper panel; closed: one chat line "Visit a mailbox to collect: N letters, Xg waiting." (the My auctions "Collect from mailbox" button calls it, AH/MyAuctions.lua:1020-1022, and shows itself once `ns.Mail.Open` exists, :1179) |
| `Mail.IsOpen()` | true while the mailbox is open |
| `Mail.Waiting(charKey)` | `copper, count, at` from saved `mailWaiting` (me while open: live); nil when unknown |
| `Mail.TotalWaiting()` | `copper, count, newestAt` over `Data.CharsOnMarket()`; zeros when nothing known |
| `Mail.CollectNextClick()` / `Mail.GoldNextClick()` | one take; only from our button's click or the key button |
| `Mail.NextState()` | `{ letters, money, items, nextText, canPress }` for the panel and probe |
| `Mail.BuildSettingsCard(parent)` | card "Mailbox" (shape in 8.1): check "Show the helper beside the mailbox" (`mail.panel`), and a line "Auction house cut: 5% (measured)" / "(estimated)" |

### 3.3 Integrator additions other builders call

**Core.lua.** Module list (Core.lua:38-39) gains `"Ledger", "Mail", "Look", "LedgerPage", "Overview",
"Insights", "Disenchant"`. Binding strings (after Core.lua:633) for the two new key buttons (section 9).
No slash change: Appearance and LedgerPage register theirs (a later `ns.RegisterSlash` with the same
name replaces Core's `look`, Core.lua:497-503, 613).

**Data.lua** (new functions; also the defaults in section 5):
```lua
-- Characters on the current market (c.market == MarketKey() or c.market == nil), me first, then by
-- name. Always includes me once Data.CharKey() is known (c may be nil before the first write).
-- -> { { charKey, name, class (classFile), isMe, c = chars[charKey] or nil (read-only) }, ... }
function Data.CharsOnMarket() end
-- Look profiles: "Default" first, then character looks by label.
-- -> { { name = "Default", label = "All characters", isDefault = true, mine = bool },
--      { name = charKey, label = <character name>, mine = bool }, ... }   (mine = this character uses it)
function Data.LookNames() end
-- A look table by profile name, or nil. Live and read-only: copy it (Data.CopyTable) before SaveLook.
function Data.GetLook(name) end
```
Copy and reset use the existing `Data.SaveLook(fields, scope)` (Data.lua:434) with
`Data.CopyTable(Data.GetLook(name))` or `Data.CopyTable(Data.LOOK_DEFAULTS)` (Data.lua:48-63).

**Prices.lua.** In `Prices.Record` (Prices.lua:147), after the daily point: `r.n = (tonumber(r.n) or 0) + 1`
(every stored observation, partial or not). New `Prices.GetSeen(itemID)` -> integer or nil (never seen,
or no count yet). `Data.PruneMarket` leaves `n` alone.

**UI/Window.lua.**
- `Window.Replay()`: runs the open animation again (`UI.FadeIn(frame, { dy = T().slideDist })` from
  alpha 0) and `UI.Enter` over the current page's frame; no-op when the window is hidden.
- Wash and edge (look's Theme helpers, 3.5): `paintWindow` (Window.lua:914) paints the top edge with
  `Theme.PaintEdge(f.esEdge)` when it exists (else today's line, :922), and a new `f.esWash` texture
  (BACKGROUND, sublevel 1, anchored to the content area right of the nav, between title and status
  bar, so it never reaches the rounded corners) with `Theme.PaintWash(f.esWash)`; hidden when the
  helper is missing.
- `navBottom` pages: Appearance (order 890) sits above Settings (900).

### 3.4 `ns.Disenchant` and the advisor (tips: Disenchant.lua, Tooltip.lua)

**Disenchant.lua** (data only, no UI). Our own table, written fresh from the game's known rules (plan
decision 14): by quality (2 uncommon, 3 rare, 4 epic), item level band and kind (armour / weapon;
`C_Item.GetItemInfo` quality 3rd, itemLevel 4th, classID 12th: 2 weapon, 4 armour;
ItemDocumentation.lua:626-650). Outcomes: dust, essences, shards, Nexus Crystal, with chance and
count range. Required Enchanting skill per band; Forever may differ (T33, T34).

| Function | Returns |
|---|---|
| `Disenchant.Outcomes(itemID)` | `list, info` or nil (not disenchantable, or item data not loaded: then `C_Item.RequestLoadItemDataByID`). `list = { { itemID, chance (0-1), avg, min, max }, ... }` by chance descending; `info = { skill, quality, ilvl, kind = "armour"\|"weapon", estimated = true }` |
| `Disenchant.Value(itemID)` | `copper, allPriced` - sum of `chance * avg * Prices.GetUsual(mat)` (Prices.lua:242); nil when no material has a price |
| `Disenchant.SkillOf(charKey)` | Enchanting skill from `chars[k].prof[333].skill` (saved by Craft/Recipes.lua:233-260; also matched by profession name "Enchanting" if 333 is missing - UNVERIFIED T34), or nil |
| `Disenchant.WhoCan(skill)` | `charKey, name` of the first character on this market (`Data.CharsOnMarket()`, me first) with skill >= `skill`, or nil |
| `Disenchant.MATERIALS` | set `{ [itemID] = true }` of every material; also registered with `Data.AddKeepCheck` (Data.lua:481) so their prices are kept |

**Tooltip.lua.** Keep everything that exists (post-call, guards, idempotence, combat skip,
`Tooltip.AddLineProvider` Tooltip.lua:34, "Used in" provider :50). Add:
- New lines, each its own `settings.tooltip.<key>` (default on, read `~= false` as now):
  `advice` (Suggestion), `vendor` (Vendor price), `disenchant` (Disenchant value plus one line per
  material, e.g. "75% Vision Dust x1.5" with its usual price), `seen` (the usual line's value gains
  "· seen 1,024", `Prices.GetSeen`), `deposit` (24-hour deposit for one and for the stack, and the
  stack size).
- `Tooltip.LINES`: ordered `{ { key, label, tip }, ... }` for all 11 keys: the 6 existing (labels and
  tips as Setup/Settings.lua:40-47 today) then `advice`, `vendor`, `disenchant`, `seen`, `deposit`.
- `Tooltip.Advice(itemID, count)` -> `{ key = "vendor"|"ah"|"disenchant"|"keep"|"hold", text, reason }`
  or nil. Rules (decision 14): AH only for unbound items (`bindType` 14th return: 1 = bind on pickup
  counts as bound, 4 quest too) and only when it sells (`Prices.GetPerDay` non-nil and > 0) and
  `Rules.AfterCut(usual * count) - deposit` beats vendor by the margin (`settings.advisor`: `mode
  "pct"` -> vendor * (1 + pct/100), `"fixed"` -> vendor + fixed copper); `hold` when the fresh lowest
  is under 70% of usual; `keep` when `Craft.Recipes.UsedIn > 0` (Recipes.lua:910); `disenchant` only
  when `Disenchant.WhoCan(info.skill)` and its value beats the other options; else `vendor` (when
  `sellPrice > 0`). Use `Rules.AfterCut` (AH/Rules.lua:217).
- Vendor line: sell price from `C_Item.GetItemInfo` 11th return (one and stack); buy price from the
  **existing** merchant recorder via `ns.Craft.Cost.VendorPrice(itemID)` (Craft/Recipes.lua:1118;
  recorder at :1064-1093). Do **not** add a second recorder (T35).
- `Tooltip.Deposit(itemID, qty, dur)` -> `copper, exact`: exact via
  `C_AuctionHouse.CalculateCommodityDeposit(itemID, dur, qty)` or `CalculateItemDeposit(loc, dur, qty)`
  (AuctionHouseDocumentation.lua:11, 28) with a bag location from `ns.Inv.BagSlots()`
  (Inventory.lua:238) while `ns.AH.IsOpen()`; each exact read stores the rate
  `deposit / (sellPrice * qty)` in `client.deposit[dur]` (5.2). Otherwise `sellPrice * qty * rate`
  with the learned rate, else 0.30 for dur 2 (shown with "~"; UNVERIFIED T36). `dur` = 2 (24 h,
  label `Rules.DurationLabel(2)`, AH/Rules.lua:154).
- `Tooltip.BuildSettingsCard(parent)` (8.1): replaces Settings' "Tooltip lines" card; checks for
  `Tooltip.LINES` in two columns, then a "Sell or vendor margin" row: Segmented "Percent | Fixed"
  (`advisor.mode`), a Stepper 0-200 step 5 (`advisor.pct`) or `UI.MoneyInput` (`advisor.fixed`);
  syncs itself on `SettingsChanged`.
- Nothing new is read in combat (the post-call already returns, Tooltip.lua:110).

### 3.5 `ns.Look` (look: Look/Share.lua, Look/Appearance.lua, Theme.lua, Setup/Welcome.lua)

- **Share.lua:** `Look.Share.Encode(look)` -> string; `Look.Share.Decode(text)` -> `fields` or
  `nil, errorText`. Our own short format, version-tagged (e.g. `ESC1;scheme=class;...`), whitelisted
  keys from `Data.LOOK_DEFAULTS`, values range-checked and clamped, colours as `RRGGBB`, unknown keys
  ignored, a newer tag refused with "made by a newer version".
- **Appearance page** (`"appearance"`, 7): every look control, moved out of Settings: scheme
  (EmberSoul / My class colour / Make my own), buttons (Ember / Class colour), custom colours (two
  swatches through the game's `ColorPickerFrame:SetupColorPickerAndShow`, as Settings.lua:90-114 does
  today, rewritten), gradient direction (4: right, left, down, up = `look.dir` "RIGHT" "LEFT" "DOWN"
  "UP"; old "HORIZONTAL" reads as RIGHT, "VERTICAL" as DOWN), gradient strength (0-100 step 10),
  background opacity (50-100 step 5), corners, motion (Off / Subtle / Full) plus **Replay**
  (`ns.Window.Replay` if present), heading and text font (Cinzel / Inter / Game font), font size
  (10-18), window scale (80-130 %). Profile: "Use it on" (All my characters / Just <name>, as
  Settings.lua:339-350), "Copy from" (Dropdown of `Data.LookNames()`), Reset (to `LOOK_DEFAULTS` for the
  current scope, second press to confirm). Live preview card (sample panel, buttons, chip, pill, mini
  chart) in the current look. Share (a selected edit box with `Encode`) and Import (paste ->
  `Decode` -> `Theme.SetPreview(fields)` -> Apply saves with `Data.SaveLook`, Cancel ->
  `Theme.ClearPreview()`; `onHide` always clears a preview). All saves go through `Data.SaveLook`
  (fires `LookChanged` -> `Theme.Refresh`).
- `Look.BuildSettingsCard(parent)` (8.1): card "Appearance": one line "Colours, fonts, corners, motion
  and window size." and a button "Open Appearance" -> `ns.OpenPage("appearance")`.
- `Look.Open()` -> `ns.OpenPage("appearance")` (Welcome before setup is handled by `ns.OpenPage`).
- **Theme.lua:** keep every existing token and function. Add: `t.gradDir` normalised to
  RIGHT/LEFT/DOWN/UP; `t.washAlpha` (derived from `gradStrength`, 0 at strength 0); and
  `Theme.PaintEdge(tex)` (accentA -> accentB along the horizontal part of `gradDir`) and
  `Theme.PaintWash(tex)` (accentA -> accentB along `gradDir` at `washAlpha`, fading). Both are safe to
  call any time and use `Theme.Gradient` (Theme.lua:416).
- **Welcome.lua:** TEXT (Welcome.lua:34-37) points at the Appearance page instead of Settings; step 1
  adds the line "More options later on the Appearance page." Nothing else changes.

### 3.6 Pages (pages: Overview.lua, Gold/LedgerPage.lua, Gold/Insights.lua, UI/Charts.lua)

Each page builds on first show, refreshes in `onShow`, and while shown listens (debounced 0.3 s) to
`LedgerChanged`, `MailChanged`, `AuctionsUpdated`, `PricesUpdated` (2 s), `CraftCostsChanged`,
`InventoryChanged`, `MarketChanged`, as it needs. Empty, loading and "no data yet" states for a new
character. Character filter chips: "All" plus `Data.CharsOnMarket()` (class-coloured dot), session only.

**Overview** (`"overview"`, home): gold on hand (`Ledger.TotalMoney`), Today's net
(`Ledger.Totals(k, 1).net`), 30-day net (`Totals(k, 30)`), gold on the market (`Ledger.OnMarket`),
gold-over-time `Charts.Line` from `Ledger.Series` with 7D / 14D / 30D / All chips
(`settings.overview.range`, 0 = All), "Where it came from" and "Spent on" (`Charts.HBars` from
`Totals(...).bySource`, labels `Ledger.SourceLabel`; click -> `LedgerPage.Show{ filter = key }`), Best
moves cards: profitable craft (this character: `Craft.Recipes.Professions(me)` Recipes.lua:838,
`Recipes.List` :865, `Cost.Warm` :1387 then `Cost.Recipe` :1331, best `profit * perDay` with profit >
0; click -> `ns.Craft.SetView(me, skillLineID)` :1030 then `ns.OpenPage("make")`), buy deal (current
market items, spread 200 per frame: fresh lowest within 24 h at <= 70 % of usual and `GetPerDay` >= 1;
click -> AH open: `ns.OpenPage("browse")` then `ns.AH.Browse.SelectItem(itemID)` (AH/Browse.lua:1858),
else `Insights.ShowItem`), undercut (`ns.AH.Auctions.GetCounts()` AH/MyAuctions.lua:417 `.undercut`;
click -> `ns.OpenPage("auctions")`), mail waiting (`Mail.TotalWaiting()`; click -> `Mail.Open()`),
each hidden or "nothing right now" when empty. Recent activity: `Ledger.Recent(k, 6)`.

**Ledger** (`"ledger"`, group `gold`): Everything / Earned / Spent (Segmented), character chips,
14-day `Charts.Bars` (`up` = inn, `down` = out, from `Ledger.DayPoints`), earned-from and spent-on totals
per source (Travel and Training included), entry table (`UI.ScrollList` + `UI.HeaderRow`: When,
Character, Source, Detail, Amount), "Copy as text" (a selected multi-line edit box with
`Ledger.CopyText`), and a "Balanced" pill per character from `Ledger.Balance` (good when ok, warn "Off
by 1g 20s" otherwise).

**Insights** (`"insights"`, group `gold`): item picker (owned items `ns.Inv.GetOwnedSet()`
Inventory.lua:246, shopping list, recent ledger items, plus `ShowItem`), price history `Charts.Line`
(lowest and usual from `Charts.PricePoints(itemID, days)` Charts.lua:679) with a listed-quantity
`Charts.Bars` under it sharing the days (qty from `Prices.GetHistory` Prices.lua:313), at a glance
(usual, week trend %, 30-day range, swings in plain words), the "You:" line (own count, sold in 30 days
from `Ledger.Recent(nil, 1000, "ahSale")` by itemID, average paid `Prices.GetCost` Prices.lua:391),
day-of-week pattern, best earners over 30 days (from the same `Ledger.Recent`), and a storage estimate
(counted over frames from `Data.db`, read-only, shown with "~"; T13).

**UI/Charts.lua, additive only.** `Charts.HBars(parent, opts)` - horizontal bars, one row per item:
`opts = { height, title, color = token, formatValue, onClick(item), emptyText }`, method
`:SetItems({ { key, label, value }, ... })` (sorted by caller), rows fit their labels (truncate with
`UI.TruncTooltip`); repaint via `Theme.Register`. Any other helper is new; `Line`, `Bars`,
`PricePoints`, `PriceSeries` keep their behaviour (Browse uses them).

| Module | Function | Does |
|---|---|---|
| `ns.Overview` | `Overview.Refresh()` | recompute and redraw if built |
| `ns.LedgerPage` | `LedgerPage.Show(opts)` | `opts = { char = charKey, view = "all"\|"in"\|"out", filter = sourceKey }`, then `ns.OpenPage("ledger")` |
| `ns.Insights` | `Insights.ShowItem(itemID)` | selects the item, then `ns.OpenPage("insights")` |

## 4. Signals (payload only; `ns.Fire` / `ns.Listen`)

| Signal | Args | Fired by | Heard by |
|---|---|---|---|
| `LedgerChanged` | `charKey` | Ledger, after every booking and on login reconcile | pages |
| `MailChanged` | `open (bool)` | Mail: `MAIL_SHOW`, `MAIL_CLOSED`, inbox update (debounced), after a take | Overview, Mail panel |
| `SellPosted` (existing) | `{ itemID, qty, each, dur, ... }` | AH/Sell.lua:941 | Ledger: `Expect("ahDeposit", ...)`, MyAuctions |
| `SettingsChanged` (existing) | `path, value` | Data.Set | Tooltip card, Mail card, Settings, MyAuctions/Sell/Craft (`ahCutPct`) |
| `LookChanged` / `ThemeChanged` (existing) | `name` / `tokens` | Data.SaveLook / Theme.Refresh | Appearance, everything painted |
| `AuctionsUpdated`, `PricesUpdated`, `InventoryChanged`, `CraftCostsChanged`, `VendorPricesUpdated`, `AHOpened`, `AHClosed`, `PageShown`, `PageHidden`, `MarketChanged`, `SetupDone`, `PlayerReady`, `DataReady` (existing) | as today | as today | as needed |

No other new signals. `EmberSoulCoffersAPI` public signals do not change.

## 5. Saved data

### 5.1 Per character (`chars[charKey]`, made on demand through `Data.Char(true)`, only when `CanWrite`)

```lua
money = 12345,          -- copper, last known GetMoney() (Ledger)
moneyAt = 1765700000,   -- time() of that read (Ledger)
ledger = {              -- Ledger
  start = { t = time(), money = copper },              -- when booking began; never moved
  days = { [day] = { [source] = { inn = copper, out = copper } } },   -- kept forever (plan 5)
  recent = { pos = 0, list = {} },                     -- ring of 1000: list[pos] is the newest
  -- entry: { t = time(), s = source, c = signed copper, d = detail text or nil,
  --          i = itemID or nil, q = qty or nil }
},
mailWaiting = { copper = n, count = n, at = time() },  -- Mail
```
Only the logged-in character's table is written. Alts are read-only.

### 5.2 Account-wide (integrator adds to `Data.DEFAULTS`; all additive, `SCHEMA` stays 1)

```lua
settings.tooltip = { usual, lowest, perDay, usedIn, own, age,          -- existing, true
                     advice = true, vendor = true, disenchant = true, seen = true, deposit = true },
settings.advisor = { mode = "pct", pct = 20, fixed = 5000 },   -- "pct" | "fixed"; fixed in copper (50s)
settings.mail = { panel = true },
settings.overview = { range = 14 },                            -- 7 | 14 | 30 | 0 (All)
settings.ledger = { range = 14 },
client.deposit = {},          -- [durIndex] = { rate = number, at = time() } (Tooltip.Deposit)
markets[mk].items[id].n       -- seen counter (Prices.Record), no default
```
`vendor = { [itemID] = copperEach }` already exists (written by Craft/Recipes.lua). No disenchant
counters are stored: recording real outcomes would need `UNIT_SPELLCAST_*` (forbidden, plan 7) or the
unverified `GetLootSourceInfo`; T33 is checked by hand with probe `disenchant`.

## 6. AH hook points (gold writes exactly these; nothing else in AH files)

Each is one line, placed **after** the restricted call in the same click, guarded:
`if ns.Ledger and type(ns.Ledger.Expect) == "function" then ns.Ledger.Expect(...) end`

| File:function:line (0.2.6) | After | Call |
|---|---|---|
| `AH/Browse.lua` buy-now handler, :721 | `C_AuctionHouse.PlaceBid(l.auctionID, l.buyout)` | `Expect("ahBuy", { copper = l.buyout, itemID = r.itemID, qty = l.qty })` |
| `AH/Browse.lua` `onBid`, :749 | `C_AuctionHouse.PlaceBid(l.auctionID, amount)` | `Expect("ahBuy", { copper = amount, itemID = r.itemID, qty = l.qty, detail = "Bid" })` |
| `AH/Browse.lua` `onBuyCommodity`, :777 | `C_AuctionHouse.ConfirmCommoditiesPurchase(B.itemID, B.qty)` | `Expect("ahBuy", { copper = B.quoteTotal, itemID = B.itemID, qty = B.qty })` |
| `AH/MyAuctions.lua` `A.CancelRow`, :716 | `C_AuctionHouse.CancelAuction(id)` | `Expect("ahCancel", { copper = cost, itemID = r.itemID, qty = r.qty })` |
| `AH/MyAuctions.lua` `finishRepost`, first line of :746 | (runs after both the direct post and the confirm) | `Expect("ahDeposit", { itemID = p.row and p.row.itemID, qty = p.qty })` |

Sell posts: the Ledger listens to `SellPosted` (AH/Sell.lua:941, fired after the post or its confirm)
and calls its own `Expect("ahDeposit", { itemID = p.itemID, qty = p.qty })`. The header comment of
AH/MyAuctions.lua (line 24, "The mailbox link stays hidden until chunk 3") may be updated by gold.

## 7. Pages, nav, opening

### 7.1 Registration (`ns.Window.RegisterPage(id, def)` Window.lua:170; def fields at :165)

| id | title | where | order | registered by |
|---|---|---|---|---|
| `overview` | Overview | top level, first (home; `settings.window.page` already defaults to it, Data.lua:76) | 10 | Overview.lua |
| nav group `gold` | Gold | `Window.RegisterNavGroup("gold", { title = "Gold", order = 40 })` (Window.lua:190) | 40 | LedgerPage.lua |
| `ledger` | Ledger | `navGroup = "gold"` | 10 | LedgerPage.lua |
| `insights` | Insights | `navGroup = "gold"` | 20 | Insights.lua |
| `appearance` | Appearance | `navBottom = true`, `noRemember = true` | 890 | Look/Appearance.lua |

Existing: `ah` group 20, `craft` group 30, `settings` 900 (bottom). Guard with
`if ns.Window.RegisterPage then`.

### 7.2 Opening another page

`ns.OpenPage(id)` (Core.lua:461; before setup it opens Welcome). Group ids open the group's last page.
To pass a filter, set it through the target module's function (`LedgerPage.Show`, `Insights.ShowItem`)
which stores it and calls `ns.OpenPage`; the page reads it in `onShow`.
Status bar: `ns.Window.SetStatus(key, text, color, order)` (Window.lua:799); only Mail adds one
(`"mail"`, order 25). Sidebar cards: none new.

### 7.3 Window.lua (integrator)

`Window.Replay()`, the wash texture and `Theme.PaintEdge` use (3.3). Nothing else.

## 8. Settings integration (integrator, Setup/Settings.lua)

### 8.1 Card shape (as `Rules.BuildSettingsCard`, AH/Rules.lua:832-940)

A builder's card is a `UI.Panel` with `esHead` (heading font string at TOPLEFT +16, -14), `esRows`
(frames with `esH`, `esGap`, `esNeed()` and optional `esOff`), `esHeight`, and `card:esLayout()` for
standalone use. Settings' `placeRows` / `cardNeed` (Settings.lua:183-209) lay it out. Each card keeps
itself in step with saved data (its own `SettingsChanged` / `LookChanged` listener).

### 8.2 What the integrator changes

- Remove the look cards and their sync: `buildSchemeCard`, `buildFontsCard`, `buildWindowCard`,
  `openPicker`, `swatchButton`, `saveLook`, `lookScope`, `scopeItems` if unused (Settings.lua:66-140,
  311-406, sync :631-652). Remove `buildTooltipCard`, `TOOLTIP_LINES` and the `c.tips` sync
  (:40-47, 274-297, 626-628).
- New `buildCards` (Settings.lua:408): left `{ owner, prof, selling (Rules), tooltip
  (Tooltip.BuildSettingsCard) }`, right `{ appearance (Look.BuildSettingsCard), alerts, mailbox
  (Mail.BuildSettingsCard) }`; each external card looked up at call time and skipped when nil.
- The header comment's card list and `Options` probe text follow.

## 9. Slash commands and key bindings

- `ledger`: `ns.RegisterSlash("ledger", function() ns.OpenPage("ledger") end, "open the gold ledger")` (LedgerPage.lua).
- `look`: `ns.RegisterSlash("look", function() ns.Look.Open() end, "open Appearance")` (Appearance.lua).
- Key buttons (gold, at `PlayerReady`, `UI.KeyButton` Widgets.lua:957):
  `EmberSoulCoffersCollectNextButton` -> `Mail.CollectNextClick()`,
  `EmberSoulCoffersGoldNextButton` -> `Mail.GoldNextClick()`.
- Integrator: Core.lua strings
  `_G["BINDING_NAME_CLICK EmberSoulCoffersCollectNextButton:LeftButton"] = "Collect next letter"` and
  `_G["BINDING_NAME_CLICK EmberSoulCoffersGoldNextButton:LeftButton"] = "Collect next gold"`; two
  `<Binding name="CLICK ...:LeftButton" category="BINDING_HEADER_EMBERSOULCOFFERS"/>` lines in
  `Bindings.xml`. These two names are the only new globals of the chunk.

## 10. Probe sections (`ns.Probe.Register(name, fn(add))`, Core.lua:545; read-only, own pcall)

| Section | Owner | Lines |
|---|---|---|
| `ledger` | gold | tracking on, start, saved vs live money, Balance (me), pending Expects, last 8 bookings (source, copper, detail), last 10 context events with time offsets around `PLAYER_MONEY` (T29) |
| `mail` | gold | mailbox open, `GetInboxNumItems` both values, waiting copper/count, `IsCommandPending`, last take and its result, last invoice (type, bid, deposit, consignment, count) and measured cut (T27, T28, T37) |
| `overview` | pages | built, range, best-move picks and their scores, deal-scan items and time |
| `insights` | pages | selected item, history points, storage estimate parts |
| `look` | look | look name, profiles, dir / strength / washAlpha tokens, Share round-trip self-test (Encode -> Decode equal), preview active |
| `disenchant` | tips | table bands, materials priced, Enchanting skill per character (T34), outcomes and value of the item in GameTooltip (T33) |
| `advisor` | tips | line settings, margin, learned deposit rates (T36), vendor buy prices stored (T35), `Prices.GetSeen` present, advice for the item in GameTooltip |
| `data` (existing) | integrator | adds: characters on market, `Prices.GetSeen` available |

## 11. Must not touch

- **gold:** any AH file line other than section 6; `Prices.lua` (cost basis stays Browse/Prices'); the
  Window; Settings; other modules' saved keys (only `money`, `moneyAt`, `ledger`, `mailWaiting`,
  `settings.ahCutPct` / `ahCutMeasured` via `Data.Set`, and `settings.mail` via its card).
- **pages:** existing chart functions' behaviour; `ns.Ledger` / `ns.Mail` internals (call the API);
  any saved data except `settings.overview.*` / `settings.ledger.*` via `Data.Set`.
- **look:** Settings.lua (the integrator removes the old cards); Window.lua (call `Window.Replay` /
  rely on the integrator's wash); `Data.lua` (use `SaveLook`, `LookNames`, `GetLook`); Welcome's steps 2-3.
- **tips:** Craft/Recipes.lua's merchant recorder (read `Cost.VendorPrice`); Prices.lua (the integrator
  adds `GetSeen`); Settings.lua; any saved key except `client.deposit`.
- **integrator:** the builders' files, except syntax-only fixes reported back.
- **everyone:** `UI/Widgets.lua`, `Scan.lua`, `Inventory.lua`, `AH/Takeover.lua`, `AH/Sell.lua`,
  `AH/Rules.lua`, `AH/Shopping.lua`, `Craft/*`, `Bindings.xml` (integrator only), Custom Map Skin, `_ref`.

## 12. Tests owned (mark code `-- UNVERIFIED (Tnn)`) and report back

T27 (one take per press, first take after `MAIL_SHOW`), T28 (invoice values, cut), T29 (event order),
T30 (loot secrets), T31 (legacy mail/loot/repair signatures): gold. T33 (disenchant table), T34
(Enchanting skill), T35 (vendor buy prices), new **T36** (deposit away from the AH and the 24-hour
rate): tips. New **T37** (secure-transfer confirm on taking a stranger's money): gold. T13 (storage):
pages' estimate, integrator's final check.

Each builder reports: files written, every public function as built (signature), any deviation from
this contract or gap found (do not reach into another module's locals), UNVERIFIED marks added, the
luaparse51 result, and the in-game steps that exercise their part.
