# EmberSoulCoffersAPI v1: the contract between Coffers and Firesale

Owner of both addons: Nick (CurseForge **ExGadris**). Written 2027-01-01 in the Firesale chat, from the Firesale plan ([EmberSoul_Firesale_Daylight-plan.md](EmberSoul_Firesale_Daylight-plan.md), §6, §9, §14). **Draft: nothing is built.**

**Who does what.** The **Coffers chat builds this API inside Coffers** and has the last word on its names and internals. This document is what Firesale needs and what it will be built against. Firesale's 1A and 1B are built against it at the same time as Coffers, and work without it (greyed "needs EmberSoul Coffers"). If the Coffers chat changes a name, a return value or a rule here, it updates this file and tells Nick, so the Firesale chat can follow.

**How it was made.** Four readers mapped each need onto Coffers 0.6.1's code, a drafter wrote the contract, and a critic checked every citation and claim against the code. The critic's fixes are folded in. Line numbers below are from **Coffers 0.6.1** and only point the way.

## 1. What Firesale needs (plan §9, version 1)

For an item (an itemID or a link):

1. Is Coffers ready (data loaded, prices known)?
2. Coffers' advice (Vendor / Auction / Wait / Disenchant / Keep), **exactly as its tooltip decides it**, including its margin, the cut and the deposit risk.
3. Prices: usual, lowest, listed, sold a day, and how old they are.
4. Vendor value, the auction cut, the deposit.
5. Disenchant value, and which of the player's characters can disenchant it.
6. Is it used in one of my known recipes?
7. Is it on my shopping list?
8. How many do I own: bags / with bank / all characters?
9. Tell me when prices change.
10. **Ledger:** Firesale's confirmed vendor sales appear in Coffers' ledger with their items, and nothing is counted twice.

Firesale asks per bag slot on bag updates and per tooltip, so the hot calls must be cheap.

## 2. Rules of the contract

1. **One new global: `EmberSoulCoffersAPI`**, published by a new `API.lua` that loads **last** in Coffers' `.toc`. Nothing else in Coffers becomes global. Its saved data, `ns` modules and function names stay private and may change behind the API at any time.
   - **Never reuse `ns.API`:** inside Coffers that already holds DaylightUI's API (Core.lua ~548, Tooltip.lua:34, `ns.OpenOptions`). API.lua keeps its implementation in a file-local table (or a new `ns.Public`).
2. **Published in every state.** If Coffers loaded at all, the table exists.
   - While Coffers is idle (`ns.idle`: 'nodui', 'off', 'old') or switched off (`ns.dead`), `Ready()` returns false with a reason, and every data call returns nil.
   - So for Firesale, **no table** means "not installed" ("needs EmberSoul Coffers"), and **a table that isn't ready** means "installed, but off or still loading" (shown with the reason).
   - API.lua must **not** start with Coffers' usual `if ns.idle then return end`. It checks that each wrapped function exists (`type(fn) == "function"`), because idle files never define theirs.
3. **Read only.** No call writes Coffers' data for Firesale, except the ledger hand-off (§5), which only labels gold Coffers saw itself.
   - Coffers may still update its own data while answering: `Tooltip.Deposit` can learn a deposit rate, and a shopping-list rebuild tidies `shop.removed`.
   - Firesale never changes or keeps a table Coffers hands it.
4. **Never raises an error into Firesale.**
   - `Ready`, `Has`, `Status` and the version fields are plain reads, with no wrapper. After a switch-off they answer `false, "off"` from `ns.dead` / `ns.deadReason`.
   - Every other call runs through a wrapper that reports success, e.g. `ns.Call(function(...) return true, impl(...) end, "API <Name>", ...)`. It returns `nil, "error"` when the first result isn't true. This is needed because `ns.Call` drops its false on an error, and returns nothing after 5 errors and once dead (Core.lua:156-161).
   - Bad input (nil, a secret value, a non-item, count < 1) returns `nil, "badItem"` / `nil, "badArg"`.
   - Errors in Firesale's callbacks are caught the same way.
5. **nil means "don't know", never "none".** Every call answers `nil, why` when it can't answer.
   - "None" is always an explicit value: 0 owned, 0 recipes, false for "not on the list", false for "can't be disenchanted".
   - Before Coffers is ready its internals answer 0 or nil for "not used", "nobody" and "no price". The API turns those into `nil, "notready"`, so Firesale never reads them as "no price, vendor it".
6. **Units.**
   - Money is whole copper.
   - Prices are per ONE item, unless the call takes a count (Advice, Deposit and AfterCut answer for the stack).
   - Times are seconds on `time()`.
   - Item counts are units, not stacks.
7. **Scope.**
   - Prices, the cut, deposit rates and the recipe index are account-wide per Coffers market (region + ruleset, e.g. 'US-PvE').
   - Advice settings (`advisor.mode / pct / fixed`, `tooltip.disenchant`) come from the player's DaylightUI profile, so they can change on a profile switch.
   - "All characters" means characters on the same market, plus characters whose market is unknown.
8. **Items** are accepted as a number, a numeric string, a link or an `item:NNN` string, parsed once to an itemID (`tonumber`, else `link:match("item:(%d+)")` as Tooltip.lua:588, else `C_Item.GetItemInfoInstant`). Variants of one itemID share one answer.
9. **Cheap per slot.**
   - Plain-number calls for the hot paths: `Ready`, `Usual`, `Vendor`, `UsedIn`, `Owned`.
   - API.lua keeps a per-item memo for `Advice`, `Prices`, `Disenchant` and `Shopping`, sized for the bags, the bank and one alt view (about 512 entries), and cleared as §4 says. Memo tables are shared and read only.
10. **Writes through normal assignment are ignored**: a proxy with `__index` and a no-op `__newindex`. This isn't tamper-proof (`rawset` and reassigning the global still work), so Firesale keeps the reference it found and checks `api.version`.
11. **Same answer as the tooltip.** `Advice` with no options runs the tooltip's own decision code, not a copy: Coffers splits `Tooltip.lua` so both call one function. Text fields are English display text and are not part of the contract. Only keys, codes and numbers are.
12. **Firesale degrades, never blocks.** When a call answers nil, the feature acts as "not known yet": a Keep rule counts it as a match, and a Sell rule stops there and the item waits (plan §6).

## 3. Calls

| Call | Returns | nil / false when | Backed by (0.6.1) | Firesale uses it for |
|---|---|---|---|---|
| `Has(feature)` | true if this build has the feature. v1 names: `ready advice advice.opts prices vendor cut deposit disenchant usedIn usedBy shopping owned ownedBy characters callbacks ledger.vendorSale` | never nil; an unknown name is false; works idle too | a static table in API.lua | greying options per feature, not all-or-nothing |
| `Ready()` | `true, "ok"` or `false, why`: `idle.nodui` / `idle.off` / `idle.old` / `off` / `loading` (before ADDON_LOADED) / `market` (market or character not settled; can last until `/coffers market`) | never nil. Read-only saved data (from a newer Coffers) still counts as ready | `ns.idle`, `ns.dead`, `Data.ready`, `Data.MarketKey`, `Data.CharKey`, the PlayerReady flag (Data.lua:943-955, exposed as `Data.IsPlayerReady()`) | gating every Coffers rule, condition and protection |
| `Status()` | a fresh table: `ready, why, whyText, addonVersion, market, marketLabel, readOnly, hasPrices, fullScanAt, fullScanKnown, ledger, inventoryRead, cutMeasured` | never nil; fields nil when unknown | the same, plus `D.FullScanAt`, `Ledger.IsTracking`, `Inv.IsRead()` (new) | the options page, the Overview's Coffers note, the setup guide |
| `Advice(item, count, bound, opts)` | see below | `notready` · `badItem` · `badArg` (bound missing) · `loading` (load requested; the `item` callback follows) · `noItem` (the load failed) · `nothing` (the tooltip would say nothing) · `error` | `Tooltip.Advice` / `sellAdvice` (253-300), split into a new `Tooltip.Decide(itemID, count, bound, opts)` | Always sell, the "Coffers' advice is…" condition, "auction pays less than the vendor after the cut", the tooltip line, the disenchant pointer |
| `Prices(item)` | `{ usual, usualSource ("daylight" / "median" / "last"), usualAt, lowest (the last lowest seen), listed (0 = nobody listing, nil = never known), perDay (an estimate), seen, seenAt }` | `notready` · `badItem` · `none` (never seen at the auction house) | `Prices.GetUsual` (285), `GetLowest` (234), `GetListed` (241), `GetPerDay` (308), `GetSeen` (248), plus a new `Prices.UsualSource` | the price conditions, "sells fewer than N a day", "nobody lists it", price age, Compare with |
| `Usual(item)` | `copper, at, source` (numbers only) | `notready` · `badItem` · `none` | `Prices.GetUsual`, `UsualSource` | the per-slot hot path |
| `Vendor(item)` | what a vendor pays for ONE (0 = it can't be sold), from `C_Item.GetItemInfo`'s sellPrice. Not `db.vendor` (that holds vendor BUY prices) | `loading` · `noItem` · `badItem`. Works before Ready | API.lua's own load watcher, **not** `Rules.VendorEach` (that never retries a failed load, and repaints Coffers' Sell and Rules tabs) | agreeing on vendor value; the ledger estimate |
| `Cut()` | `fraction, measured` (0.05 until measured) | `notready` before DataReady | `Data.Cut` (552-555), `db.client.ahCutMeasured` | showing the cut |
| `AfterCut(total)` | `total - floor(total * cut + 0.5)`: the tooltip's rounding, not `Rules.AfterCut`'s | `badArg` · `notready` | Tooltip.lua `afterCut` (83-85), exposed as `Tooltip.AfterCut` | comparing a price with the vendor the same way Coffers does |
| `Deposit(item, qty, duration)` | `copper, exact` (duration 1/2/3 = 2/8/24 h, default 3) | `loading` · `badItem` · `notready` | `Tooltip.Deposit` (162-178) | window detail only (Advice includes it). Not per slot at the auction house |
| `Disenchant(item, bound)` | `false` = can't be disenchanted, or `{ value, valueAfterCut (ONE item), allPriced, estimated = true, skill, who = { {name, isMe}, … } (me first; only me when bound), canMe, suggested (the tooltip.disenchant switch) }` | `loading` · `notready` · `noPrice` · `badItem` | `Disenchant.Outcomes` (223), `Value` (250), `WhoCan` (343), plus a new `Disenchant.State` to tell "loading" from "no" | the disenchant pointer ("your alt X can disenchant this") |
| `UsedIn(item)` | the number of your known recipes (any character on this market) that take it, 0 = none | `notready` · `badItem` | `Recipes.UsedIn` (926) over `getIndex` (700-746) | the "used in your recipes" protection |
| `UsedBy(item)` | `{ {name, isMe, recipes, professions}, … }` | `notready` · `badItem`; `Has("usedBy")` false until built | a new per-character reagent index | the reason text; optional for v1.0 |
| `Shopping(item)` | `false` = not on the list, or `{ manual, manualQty, recipeNeed, need, have, coming, missing, standsInFor, countedFrom, keepAll, keepUpTo }` | `notready` · `badItem` · **`partial`** (a listed recipe's materials can't be read yet, because that profession hasn't been opened, so "not on the list" isn't known) | a new `Shopping.Row(itemID)` (a copy of `S.byItem[itemID]`), plus `allRead` kept from `build()` (375-391) | the "on your shopping list" protection: keep everything of a hand-added item, and up to `keepUpTo` of a recipe material |
| `Owned(item)` | `bags, withBank, all` (unit counts; never equipped, mail, auctions, account or guild bank) | `notready` until **`Inv.IsRead()`**: the bags really were read after login (the first InventoryChanged doesn't prove that, Inventory.lua:117/286) | a new `Inv.Counts(itemID)` with the same sums as `Inv.GetOwned` (213-225), no tables | "I own more than N" |
| `OwnedBy(item)` | `{ {name, isMe, bags, bank, count, bankAt}, … }` | `notready` · `badItem` | `Inv.Where` (230-250), `Inv.BankAt` (new) | tooltip and window detail, not per slot |
| `Characters()` | `{ {id, name, realm, class, isMe, lastSeen, bankAt}, … }`, me first | `notready` | `Data.CharsOnMarket` (501-530), copied field by field | "Which characters: Only these / All except" |
| `RegisterCallback(owner, fn)` / `UnregisterCallback(owner)` | true, or `false, "badArg"`. Registering again replaces | — | API.lua's own registry, fed by `ns.Listen` | refreshing the preview, markers and window |
| `LedgerTracking()` | whether Coffers' ledger is booking gold for this character now | never nil | `Ledger.IsTracking` (356-360) | deciding whether to make the ledger calls |
| `ExpectVendorSale(itemID, count, copper, token)` · `ReportVendorSale(token, itemID, count, copper)` · `CancelVendorSale(token)` | see §5 | see §5 | `Ledger.Expect` (507-529), `Ledger.Retime` (533-549), a new `Ledger.Label` | itemised vendor sales |

### Advice in detail

`Advice(item, count, bound, opts)`:
- `count` is the whole stack (default 1).
- **Firesale always passes `bound`** (from the bag slot's `isBound`). Without it, Coffers scans every bag slot per call, and that's wrong for an item in the bank or an alt's bags. A missing `bound` answers `nil, "badArg"`.

It returns:
- `key`: one of **six**: `keep`, `disenchant`, `ah` (Auction), `hold` (Wait: market low), `unknown` (Needs a price), `vendor`.
- `sellKey`: under `keep`, the key it would have without the recipe protection, `unknown` included. It is nil only when there was no answer at all.
- the numbers the tooltip used: `vendor` (the stack), `usual`, `usualAt`, `usualSource`, `lowest`, `perDay`, `p` (the sale chance, 0.05 to 0.95, or 0.5 when unknown), `deposit`, `depositLoss`, `sale` (what the stack nets at auction after the cut and the deposit risk), `noSale` (why there's no auction case: `bound`, `noPrice`, `notSelling`, `nobodyListing` or `margin`), `de = { value, name, isMe }`, `recipes`, and `margin = { mode, pct, fixed, own }`;
- English `text`, `reason` and `note`, which are for display only.

With `opts` nil it is the tooltip's answer, key for key. With `opts`, the same formula runs, with:
- `opts.margin = { mode = "pct", pct = N }` or `{ mode = "fixed", fixed = copper each }` in place of the player's Coffers margin (Firesale's "your own margin");
- `opts.price = "usual" | "lowest" | "lower"` in place of the usual price in the auction value (Firesale's Compare with). **"Lowest" is the last lowest price seen.** When nobody is listing it (`listed == 0`), "lowest" and "lower" use the usual price instead. "Wait: market low" applies only with "usual", since it compares the lowest with the usual.

The tooltip's algorithm, which Decide keeps exactly (Tooltip.lua 53-300):
1. Bound comes from the item's bind type, or from the value passed.
2. The auction case needs the item to be unbound, to have a usual price, and not to have stopped selling.
3. The sale is `usual × count` after the cut, minus the deposit × min(5, (1 − p) / p).
4. The sale must beat the vendor by the margin (strictly greater).
5. Disenchanting (if the switch is on, and someone can) wins when it beats both the vendor and the sale.
6. With a sale, `hold` when the lowest price seen in the last 24 h is under 70% of the usual; otherwise `ah`.
7. `unknown` for an unbound non-grey with a vendor price and no usual price.
8. Otherwise `vendor` if a vendor buys it.
9. Finally, `keep` wraps any of these when the item is used in a known recipe.

## 4. Callbacks

`fn(kind, payload)` is called through the same guarded wrapper. A callback is dropped at its 5th error. Nothing fires before DataReady or while Coffers is idle.

| Kind | Payload | Fired on |
|---|---|---|
| `ready` | `ok, why` | PlayerReady (true); and, called directly from `ns.Disable` **before** `ns.dead` is set, `false, "off"` (`ns.Fire` does nothing once dead, so Core.lua calls the API's notifier first). In v1 this is the only way `ready` goes false. |
| `prices` | a set `{ [itemID] = true }`, or nil for very many or everything | PricesUpdated, DataReset. Merged per 0.5 s; nil once over 200 items. This is "tell me when prices change". |
| `advice` | nil: ask again | a change to `advisor.*` or `tooltip.disenchant`, a profile switch, MarketChanged, CharForgotten, the auction house opening or closing, and two new internal signals, `CutMeasured` (MailWatch.lua measureCut) and `DepositLearned` (Tooltip.lua learnRate) |
| `recipes` | nil | RecipesUpdated, SKILL_LINES_CHANGED |
| `shopping` | nil | ShoppingChanged (ShoppingList.lua:157) |
| `inventory` | nil: ask again | InventoryChanged. It only means "ask again", not that the bags have been read; use `Status().inventoryRead` for that |
| `item` | a set `{ [itemID] = true }`, coalesced | items Coffers was asked about while loading have loaded. This comes from API.lua's **own** `ITEM_DATA_LOAD_RESULT` watcher, not Rules.lua's debounced RuleItemLoaded |

**When API.lua clears its memos:**
- **Advice, Prices, Disenchant:** on `prices`, `advice`, `recipes` and `ready`. **Not on `inventory`**, which fires after every sale: clearing then would recompute every slot about 30 times in one selling run. The one exception is at the auction house, where the exact deposit reads the bags. The Advice memo key also includes a **settings fingerprint** (advisor.mode, pct, fixed and tooltip.disenchant, read at most once a second). It isn't yet known how a DaylightUI profile switch reaches Coffers, so the fingerprint catches it either way.
- **Shopping:** on `shopping`.
- **Owned:** on `inventory`.
- **Everything:** when `floor(time()/600)` changes, matching GetUsual's 10-minute cache.

**Firesale's side:** it doesn't re-ask `Shopping` for every slot in the middle of a selling run. The first read after a change rebuilds the whole list (ShoppingList.lua:160-163), so Firesale asks again after the run or on the `shopping` callback.

## 5. The ledger hand-off

**The rule, word for word:** *Firesale never tells Coffers how much gold moved. It only tells Coffers what a vendor-sale amount that Coffers saw itself was for.* Every gold amount in Coffers' ledger still comes from Coffers' own PLAYER_MONEY handler (Ledger.lua:772-791), and no API call books Firesale's number. So there is one ledger line per gold change, and double counting can't happen by design. If it did, the balance would run ahead of the real gold, and the next login's reconcile (734-754) would book the gap as a negative "Not seen" line. Firesale's Sold history stays in Firesale's own saved table, and neither addon adds the other's numbers to its totals.

**Why it needs an announcement:**
- Today, a gold change with no Expect waits 0.5 s, then is booked as a plain vendorSale line with no item (Ledger.lua:632-633).
- Firesale only counts a sale once the slot is empty, which can be up to 1.5 s later.
- So Firesale announces each sale just before making it.

**Each sale, Firesale's side:**
1. **Just before the sell call:** `ExpectVendorSale(itemID, count, vendorEach × count, token)`. The token is a unique string, e.g. `"FS" .. counter`.
   - Coffers adds `Ledger.Expect("vendorSale", { copper, itemID, qty, dir = "in", ttl = 3, tag = token })`.
   - It refuses with `false, "notMerchant"` unless a vendor is open.
   - When PLAYER_MONEY brings exactly that amount, Coffers books **one itemised row**, with no plain line.
   - Two sales paid as one change are split by the Expects that add up (476-495), so Firesale announces in sell order, which its one-at-a-time seller does anyway.
2. **Once the slot is empty:** `ReportVendorSale(token, itemID, count, measuredCopper)`, where measuredCopper is Firesale's own gold difference for that sale, or nil.
   - (a) The token's Expect was already used: returns `"booked"` and does nothing. This needs a short in-memory map of used tags, about 30 s.
   - (b) The token's Expect is still waiting and measuredCopper equals its copper: keep it, and return `"waiting"`.
   - (c) A held, not yet booked change of exactly measuredCopper is waiting: book it itemised and return `"labelled"`.
   - (d) A plain vendorSale row of exactly measuredCopper was booked in the last 5 s: add the item to it, the way `auctionFact` does (714-721), and return `"attached"`.
   - (e) Only when Coffers hasn't seen the change yet, and only while the vendor counts as open (within 1.5 s of closing): a new Expect with a ttl of 1 s or less, returning `"waiting"`.
   - (f) Otherwise `false, "missed"`: the line stays plain.
   - Unlike the first draft, (e) never leaves a 3-second Expect after the money has moved. That could have relabelled later loot or mail income of the same size as a vendor sale.
3. **A refused sale, a timeout or "won't buy that":** `CancelVendorSale(token)` at once, so a stale Expect can't label unrelated income.

**Rules for Firesale:**
- **Wait for the repair's gold change** (or about 1 s) before the first sale. A repair and a sale landing in one PLAYER_MONEY would be netted into one plain line, losing both the repair amount and the item.
- Keep at most a few Expects pending. Coffers holds 40 and drops the oldest (205-208), which could push out its own mail and repair Expects.
- Never send an Expect without an amount: it would match any income.

**Worst case:** the sale stays a plain vendorSale line, which is today's behaviour. Less detail, never a double count. Buy-back stays a plain vendorBuy line in v1. The calls do nothing unless `Ledger.IsTracking()`, and a ledger restart drops pending tokens.

## 6. Versioning

- `EmberSoulCoffersAPI.version = 1` is the contract's major number: no v1 call ever changes its meaning, arguments or return shape.
- Additions keep version 1 and raise `minor`: new calls, new fields, new callback kinds, new `Has()` names.
- `addonVersion` is for display only. Features are tested with `Has()`, so Coffers can ship part of v1 (for example `UsedBy` later) and Firesale greys only that part.
- Firesale checks at use time: `type(api) == "table" and api.version == 1`; `Ready()` gates data; `Has()` gates features.
  - version > 1 → "needs a newer EmberSoul Firesale";
  - no table → "needs EmberSoul Coffers".
- Firesale's `.toc` lists Coffers under `## OptionalDeps` so it loads first, but Firesale still looks the global up lazily.
- Suggested target: **Coffers 0.7.0 ships API v1.0**. The contract is public, so a copy belongs in the Coffers repo (an `API.md` that isn't shipped in the zip) and in its README.

## 7. What the Coffers chat builds, by file

- **`API.lua`** (new, last in the `.toc`): everything in §2-§6. The locked proxy, published in every state; `Has`, `Ready`, `Status` as plain reads; the success-reporting wrapper; item parsing; its own item-load watcher; the memos; the callback registry with 0.5 s / 0.2 s merging; the ledger wrappers.
- **`.toc`:** `API.lua` last; `## Version 0.7.0`.
- **`Tooltip.lua`:** split the decision into `Tooltip.Decide(itemID, count, bound, opts)`, which returns the numbers and codes. `Tooltip.Advice` and `Tooltip.Suggest` are built from it and keep their exact current answers and text. `beatsVendor` gains a margin argument and `auctionValue` a price choice. Expose `Tooltip.AfterCut`. `learnRate` fires `DepositLearned`, and the tooltip memo also listens to `CutMeasured` and `DepositLearned`.
- **`Prices.lua`:** `Prices.UsualSource(itemID)`, without changing GetUsual's returns.
- **`Disenchant.lua`:** `Disenchant.State(itemID)` returning 'ok', 'no' or 'loading'.
- **`Recipes.lua`** (optional for 0.7.0): the per-character reagent index for `UsedBy`.
- **`ShoppingList.lua`:**
  - `Shopping.Row(itemID)`, a copy, including covered rows;
  - keep `allRead` and the unread recipes from `build()` so `Shopping` can answer `partial`.
- **`Inventory.lua`:** `Inv.Counts(itemID)`, `Inv.BankAt(charKey)`, `Inv.IsRead()`.
- **`Data.lua`:** `Data.IsPlayerReady()`.
- **`Ledger.lua`:**
  - `Ledger.AtMerchant(grace)`;
  - the used-tag map (30 s);
  - recent bookings with `GetTime` stamps (5 s);
  - `Ledger.Label` doing steps (a)-(f).
  - The saved shape doesn't change: rows use the existing item and quantity fields.
- **`MailWatch.lua`:** fire `CutMeasured`.
- **`Core.lua`:** in `ns.Disable` (442-452), call the API's notifier before `ns.dead = true`.
- **Docs:** `API.md` in the Coffers repo (not in the zip), README and CurseForge.md lines, and a changelog line.
- **The offline runner:** a test that calls every API function in each state (idle, before DataReady, before PlayerReady, ready, switched off) and checks none errors and the nil/why codes are right.

## 8. Later (Firesale chunk 2): new calls, not in v1

- **Came back from the auction house twice:** nothing counts returns today. An expired entry is deleted when reposted, and letter records are keyed by name. This needs a new per-character counter, `chars[key].auctions.returns = { [itemID] = { n, at } }`. It rises only on a confirmed expiry, never on a cancel or a guess, and is cleared when the item sells. Calls: `TimesReturned(item, scope)` and `Returned(minTimes)`; `Has("returns")`; a `returns` callback. **This changes Coffers' saved data (a schema migration).**
- **"Ready to post" row** in What to do now: a new Todo kind (Window/Todo.lua), fed by **Firesale's own** public table. That table is a new global, and Nick's OK is still open (plan §14.6).
- **Coffers' Sell tab asking Firesale:** a Coffers sell rule that asks Firesale's table and caches the answer per auction house visit.
- **Restock:** `ShoppingList()` returning the whole list, under `Has("shoppingList")`.
- **Itemised buy-back (optional):** `ExpectVendorBuyback`, the same pattern as a sale, under `Has("ledger.buyback")`.
- Price drift, vendor bargains, the bags-full note and keep N across characters need no new calls.

## 9. Open questions

**For the Coffers chat and Nick (Coffers' side):**
1. **Ledger list grouping** (a change players see in Coffers): itemised vendor sales would split one vendor visit into one line per item, undoing 0.6.1's grouping (commit 52ad28a). Suggested: vendorSale groups by visit and ignores the item, and the items are listed when the group is opened.
2. Should Coffers' own `LedgerChanged` be merged to once per frame, so a 30-item run doesn't refill its pages 30-60 times? It's a Coffers-internal choice, not part of the contract, and should be checked against how its pages already debounce.
3. Publishing the table while Coffers is idle: suggested yes (§2.2).
4. Rows labelled by Firesale: suggested no extra marker (no saved-shape change).
5. A plain line equal to two sales: suggested left plain in v1.
6. `UsedBy` in 0.7.0 or later: Firesale v1 works with `UsedIn` alone.
7. The chat line when a misbehaving callback is dropped: Coffers' usual line, or quiet?
8. **A pre-existing Coffers behaviour to look at:** at a vendor, a rise in a hand-added shopping item counts as a vendor purchase (ShoppingList.lua countVendorBuys, 1173-1191). Buying back an item Firesale just sold would count as buying it.
9. Timing: a Coffers test build with API v1 is needed before Firesale 1B's Coffers section (plan §14.3, test 18). Built alongside Firesale 1A?
10. An in-game test for Coffers: does a DaylightUI profile switch reach Coffers as a settings change? The fingerprint in §4 covers it either way.

**Firesale's side, settled by Nick 2027-01-01** (recorded in the Firesale plan §6; listed here so the Coffers chat knows how its answers are used):
1. **Always sell and Coffers' `disenchant`:** the item is kept, with the disenchant pointer ("your alt X can disenchant this for ~Y"). **Always sell and `keep`:** an item Firesale names beats its Keep rules (plan decision 7), so Firesale reads `sellKey` instead: `ah` → To auction, `hold` → Wait: market low, `unknown` → Needs a price, `vendor` → To vendor, `disenchant` → kept as above.
2. **Vendor reagents and dusts** count as recipe materials and are kept like any other. No extra flag is needed from Coffers.
3. **Price age:** when there is no sighting time (a DaylightUI-only usual price), the age is the last full scan's (`Status().fullScanAt`). The age test applies only to answers that would keep the item (Auction, Wait), never to turn a Vendor answer into Needs a price.
4. **Shopping list:** keep up to what the list still needs (`missing`), alternatives (`standsInFor`) included; hand-added items (`keepAll`) keep everything.
