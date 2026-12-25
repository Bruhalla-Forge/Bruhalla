# EmberSoul Coffers (DaylightUI Plugin): plan

Owner: Nick (CurseForge **ExGadris**). Written 2026-12-24. Status: **approved by Nick 2026-12-24, with all five recommended decisions (§13).** Step 0, the test addon: tests 1, 3 and 4 passed in game; 2 and 5 aren't reported yet. Chunk 1 (0.1.0) is built and tested offline only; it waits for his in-game report. §14 lists where it differs from this plan.

Based on DaylightUI **3.0.5** (plugin API **1.32**, the copy in `current daylight ui/`) and our own EmberSoul Coffers **0.3.1**. Everything about how the two fit together was read from code. **None of it has been run in game yet.**

"Promised" below means DaylightUI documents the call and keeps it working. "Internal" means it works today, but any DaylightUI update may change it.

---

## 1. What it is

A DaylightUI plugin that adds what DaylightUI's own gold features lack:

- **Selling rules** that set the price inside DaylightUI's Sell tab.
- **Shopping lists**, filled from DaylightUI's profession window and bought at the auction house.
- **Deals, sales per day and undercut alerts** in DaylightUI's auction house.
- **All-encompassing gold tracking**: every copper in and out, from every source, on every character, with charts.
- **What to make**: your recipes ranked by profit across characters.
- **Tooltip advice**: sell, vendor, disenchant, keep or hold.

It has no look of its own. Windows, fonts, colours and motion are DaylightUI's and follow the player's DaylightUI settings.

**Not coming along:** our theme, appearance editor, Welcome wizard, window parking, profession window, craft queue, mailbox pages, full scan, and our own browse, buy and post code.

## 2. Archiving the standalone addon

- `EmberSoul_Coffers` stays exactly as it is: version 0.3.1, commit `203c857`, already on GitHub. No files in it change.
- When Nick is ready, he marks that repo **Archived** on GitHub (Settings, bottom of the page), which makes it read-only.
- The plugin gets a new folder, `EmberSoul_Coffers_Daylight`. **Nothing is pushed until Nick has a version that works.** Until then it has local git history only, with no GitHub repo, no submodule entry and no CurseForge page.

**Copying the data over.** If the old Coffers is switched on when the plugin first loads, the plugin copies prices, gold history, costs, selling rules, hand-added shopping items and recipes into its own saved table, once. It then asks the player to switch the old one off and `/reload`, and does nothing else until they do, so two ledgers never run together. It never writes to the old addon's data.

## 3. Names and files

| Item | Value |
|---|---|
| Folder / `.toc` | `EmberSoul_Coffers_Daylight` |
| Title | `EmberSoul Coffers (DaylightUI Plugin)`. DaylightUI refuses a plugin without that ending. Inside DaylightUI it shows as "EmberSoul Coffers". |
| Dependencies | `DaylightUI` |
| OptionalDeps | `DaylightUI_AuctionHouse, DaylightUI_Tooltip, DaylightUI_Bags, DaylightUI_InfoPanel, EmberSoul_Coffers` (so they load first) |
| Category / Group | `DaylightUI Plugins` / `EmberSoul_Coffers_Daylight` |
| Saved table | `EmberSoulCoffersDaylightDB` (different from the old one, so neither can overwrite the other) |
| Commands | `/coffers`, and `/dui coffers` |
| Module name | `EmberSoulCoffers` (`AuctionHouse`, `Mailbox`, `Professions` and `Tooltip` are taken by DaylightUI) |
| Logo | The existing Coffers `Media/logo.png` (Nick's art) |
| Licence | GPL-3.0, copyright ExGadris. No DaylightUI code or art inside. Every part free, as DaylightUI's licence requires. |

**Files, in load order**

| File | What it does | Where it comes from |
|---|---|---|
| `Core.lua` | Events, signals, safety wrapper, secret-value checks, timers | Ours, trimmed |
| `Daylight.lua` | **The only file that touches DaylightUI internals.** Checks that each one exists before using it | New |
| `Data.lua`, `Import.lua` | Saved table, defaults, market, one-time copy | Ours, trimmed; Import is new |
| `Inventory.lua`, `Prices.lua`, `Disenchant.lua` | What you own, price history, disenchant values | Ours, nearly unchanged |
| `Recipes.lua` | Recipe memory for every character, crafting cost | Ours, minus our window |
| `Rules.lua` | Selling rules engine | Ours, minus its settings card |
| `Ledger.lua`, `MailWatch.lua` | Gold tracking engine | Ours, plus new hooks |
| `ShoppingList.lua` | The list itself | Ours, reworked (§6) |
| `Tooltip.lua` | Tooltip lines | Ours, redrawn |
| `UI/Charts.lua` | Line and bar charts | Our drawing code, in DaylightUI's colours |
| `AH/SellRules.lua`, `AH/BuyExtras.lua`, `AH/MyAuctions.lua`, `AH/ShoppingTab.lua`, `AH/RulesTab.lua` | What we add to the auction window | New |
| `Craft/Pane.lua` | The profession window panel | New |
| `Window/*.lua` | The Coffers window: Overview, Ledger, Prices, What to make, Shopping | New pages over our existing maths |
| `Options.lua`, `DataText.lua` | DaylightUI options section, info bar text | New |

About 6,500 to 9,000 of the old addon's 39,800 lines carry over. The rest is the old look, or things DaylightUI already does.

## 4. The auction house

### 4.1 Your tabs against DaylightUI's

| | Better in DaylightUI (keep theirs) | Better in Coffers (bring over) |
|---|---|---|
| **Sell** | Fresh price check before every post. Safer posting with confirmations. Random-suffix gear priced separately. Recipes rounded to whole silver. Starting bids. Remembered amounts. Pin and hide. Right-click or drag from bags. 14 days of price bars. Click a listing to match it. | **Rules** per item, per item type and default. **Price floors** (% of usual, fixed, crafting cost, vendor). **Hold, or post at the floor.** Duration per rule. Warning when the market looks bought out. Vendor-pays-more shown *before* you press. Ready / Holding / Check marks. Sales per day. |
| **Buy** | Category tree, suggestions, recent and favourite searches, max price, bids of any amount, safer confirming, a better "usual" price. | **Shopping list** with Search all and Buy next. **Deals only.** Sales per day, what you own and average each while buying. Price chart. |
| **My auctions** | Undercut checks that know your alts, a leeway setting, safer cancelling, search and sorting, a Bids view. | **Chat alert when undercut. Repost next expired. Expired list.** |

**Do not bring:** our undercut check, posting code, buying code and full scan. Theirs are better.

**Fix while carrying over:** our "sold today" total is probably too high for stacks. DaylightUI's author notes seeing in game that a sold auction's amount is already the whole sale, while an active one's is the price of one. We multiplied both.

### 4.2 Selling rules inside their Sell tab

There is **no second Sell tab.** DaylightUI works out each suggested price in one function, and the plugin wraps it.

- The rule sets the price, using DaylightUI's fresh lowest price and its usual price. DaylightUI still searches, confirms and posts.
- **A price you type always wins.**
- An item below its floor shows as **Holding**. DaylightUI's "next item" flow then skips it, so pressing Post again and again becomes "post everything my rules allow".
- The rule's duration lights the matching button. Clicking another duration sticks for that item.
- A small **Rule** picker sits under the deposit card. The rules themselves are edited on the Rules tab.
- When your own auction is already the cheapest, DaylightUI's answer (same price) stands.
- **If our code ever errors, the item is held, never posted.** Without this, DaylightUI would fall back to its own price and the floor would silently vanish.
- **Starting state:** no rule is applied until you pick one, so installing the plugin changes no prices (decision 1).

### 4.3 Two new tabs

- **Shopping:** the list, *Search all*, and *Buy next*. Buy next opens the item on DaylightUI's Buy tab with the amount filled in, and you press their Buy button. The list counts down as you buy.
- **Rules:** ready-made and custom rules, which items use them, a default rule and one per item type. An **Expired** view on the same tab has *Repost next expired*, one item per press, with its own key binding.

### 4.4 Additions to their Buy and My auctions tabs

- Buy: a **Deals only** switch; sales per day, what you own and average each in the text under the open item; and a price chart in a side panel.
- My auctions: a chat line when one of your auctions is undercut, following DaylightUI's checks and leeway setting.

### 4.5 One search queue

The plugin never runs its own scan. Its searches go through DaylightUI's promised `AuctionPrices.Request`, so two addons never compete for the game's search limit. Every price DaylightUI sees, including its full scan, feeds our history. "Usual price" uses DaylightUI's number when there is one, so the two never disagree on screen.

## 5. The profession window

DaylightUI's window stays. The plugin docks a panel on its right edge with `AttachCraftPane`, a **promised** call.

The panel shows, for the selected recipe:
- **How many** you want. It has its own number box, because DaylightUI's only goes up to what you can craft right now.
- Each material: need, have (bags, bank and alts), missing, and price.
- **Add to shopping list.**
- Below that, the whole list with its total cost, and remove and clear.

It can be folded down to a thin strip.

**Known limit:** DaylightUI's guide says other windows make room for this panel, but its code doesn't do so. It may overlap a window on the right, so it stays narrow (about 240 px) and foldable.

## 6. Shopping lists

The old list was tied to the craft queue, which isn't coming. The new one remembers **recipes and how many**, plus items added by hand, and works out the materials each time. That also fixes three known faults:

- Two recipes sharing a material now add up correctly.
- Materials you removed stay removed after `/reload`.
- Things you bought that are still in the mail aren't asked for again.

New: materials a vendor sells go in their own **From a vendor** group and are left out of *Search all*, once the plugin has seen them at a vendor.

The same list appears in three places: the profession panel, the auction house tab and the Coffers window. A right-click menu copies it as text.

## 7. Gold tracking

DaylightUI's ledger covers **mail and auctions only**, and shows only at a mailbox. Ours covers everything: loot, vendor sales and purchases, repairs, quests, trades, travel, training, mail, auctions, deposits, postage, and gold that changed while the addon was off.

**Ways to open the Coffers window** (asked for by Nick, 2026-12-24). Each button has its own switch in the options:

- A **minimap button**. DaylightUI's minimap drawer collects it when the drawer is on.
- A **coin icon in the auction window's header**, next to the close button. Not a sixth tab: five tabs leave only 147 px free.
- A **coin icon in the bag window's icon row**. Internal, so it switches off alone if an update breaks it.
- The info bar text, a key binding and `/coffers`.

**The Coffers window:**

| Tab | Shows |
|---|---|
| **Overview** | Gold on hand for all characters, today, last 30 days, gold on the market, gold over time, where it came from and went, and best moves (a craft, a deal, undercut auctions, mail waiting) |
| **Ledger** | Every entry, with filters for character, time range, earned or spent; daily bars; copy as text |
| **Prices** | One item's history: lowest, usual, listed, week trend, best day of the week, your own sales; best earners |
| **What to make** | Recipes from every character ranked by profit and how fast they sell; *Add missing to shopping list*; opens the recipe if that profession window is open |
| **Shopping** | The list, away from the auction house |

**Info bar text:** today's net gold through the promised `AddDataText`. Its tooltip lists the main sources, and a click opens the window.

**New listening needed**, because the mail and auction windows are DaylightUI's: gold sent and postage, cash-on-delivery payments, repairs (including DaylightUI's auto-repair), and which item an auction purchase was. All of it only listens.

DaylightUI's own ledger is left alone. Totals will differ because ours counts more, and the Ledger page says so.

## 8. Tooltips

DaylightUI already shows the auction price, its age, the vendor price, disenchant value (enchanters only) and what you own. Ours adds one **Coffers** section with only what's missing:

- **Suggestion** with a short reason
- Sales per day
- What it disenchants into, with chances and values, and which of your characters can do it
- Deposit
- Used in N of your recipes

Each line has a switch. "Usual price" is added only if DaylightUI's own usual line is off (its default). Shift follows DaylightUI: stack by default, Shift for one. If DaylightUI's tooltips are off, the lines go on the game's tooltip instead.

## 9. Settings and saved data

**In DaylightUI's options**, under Plugins > EmberSoul Coffers: tooltip lines, sell-or-vendor margin, undercut alerts, deal threshold, which auction house additions are on, the profession panel, history length and reset buttons. These follow the player's DaylightUI profile.

**In our own saved table**, never in profiles because it's too big: price history, ledger, recipes, costs, selling rules, shopping list.

**Price history:** 90 days of daily prices plus 6 months of weekly ones, stored only when a price changes. The old format would reach about 45 MB; this should land around 4 to 5 MB. Both are estimates, and the real size is checked in game and shown in the options.

**Market:** worked out from the game's own ruleset information, as DaylightUI does. The player is asked once only if that fails.

## 10. When things are missing

| Situation | What happens |
|---|---|
| DaylightUI's Auction House addon is off, or the player uses the game's window | No auction additions. Shopping list, gold and prices still work |
| Player switches windows during a visit | Additions go with DaylightUI's window and return with it |
| Auction house opened in combat | The game shows its own window. Ours stay away until next time |
| DaylightUI's profession window is off | No panel. The list stays available in the Coffers window |
| DaylightMogul installed | It takes over those windows, so our additions step aside, with one chat line |
| A DaylightUI update renames something we use | Only that addition turns off, with one chat line. Gold and price recording continue |
| An error in our code | The hook is removed and DaylightUI's window works as normal |

## 11. Build plan

**Step 0: a small test addon first** (decision 2). A throwaway addon, not part of the plugin (`builds/EmberSoul_CoffersTest/`, kept out of git), that answers the five questions the design rests on:

1. Do two extra tabs fit and work in DaylightUI's auction window?
2. Does a wrapped price show in the Sell tab, and does a typed price still win?
3. Does our own button open an item on their Buy tab with the amount filled in, and does buying then work?
4. Does the profession panel fit on Nick's screen, with and without the auction house open?
5. Does a post called from our own button go through (needed for *Repost next expired*)?

If one fails, only that part changes: a side window instead of tabs, or an item loaded into their Sell tab instead of a one-press repost.

**Chunk 1: auction house, shopping, profession panel, tooltips.** Everything in §4, §5, §6 and §8, plus the data copy, options, price history and recipe memory. The gold engine starts recording here too, so there is real history to look at by chunk 2.

*What to try:* first load with the old addon on, then off. A rule with a floor on one item and on an item type; a held item; a typed price over a rule; duration per rule; posting a run. The Shopping tab: Search all, Buy next for a stack and for gear, and the countdown. Deals only. An undercut alert from an alt. Repost an expired auction. The profession panel on several professions, an enchant, and with the auction house open. Tooltips in both DaylightUI styles, in combat, and with DaylightUI's tooltips off. Each "missing" case in §10. `/reload` throughout.

**Chunk 2: the Coffers window and gold tracking.** Everything in §7 including every way to open the window, What to make and the info bar text, then release preparation (README, CurseForge text, version). Pushing and publishing happen only when Nick says so.

*What to try:* one of every gold source, including auto-repair, COD, sending gold, an outbid refund and logging out and in. Every tab with all characters and one. Charts, ranges, filters, copy as text. What to make against a hand-worked recipe. DaylightUI accent, font and scale changes with the window open. Saved data size.

## 12. Risks

| Risk | Answer |
|---|---|
| The auction house additions and the Coffers window use DaylightUI internals | All in `Daylight.lua`, each checked before use, each switching off on its own. Re-test after every DaylightUI update |
| Almost none of the old auction, gold or tooltip code was ever confirmed in game | Chunk checklists treat all of it as new |
| Searching, alerts and scanning share one game limit | Everything goes through DaylightUI's queue |
| The header may be too crowded with five tabs | Step 0 checks it. Fallback: one "Coffers" tab holding both |
| Copied price history doesn't fit the new format | Convert on copy; the old data is never touched |

## 13. Decisions (Nick approved every recommendation, 2026-12-24)

1. **Starting selling rule.** Recommended: none, so prices behave as DaylightUI's until you pick a rule. The old Coffers default was *Match the market*, which posts at the usual price even when others are cheaper.
2. **Test addon first (step 0).** Recommended: yes. It's a few minutes in game and protects the whole design.
3. **Button beside the materials too?** The docked panel is the safe way. A second button right by DaylightUI's Materials list is possible, but relies on an internal. Recommended: leave it out, and decide after using the panel.
4. **Keep your DaylightUI copy out of git.** `current daylight ui/` isn't ignored by git, and DaylightUI's licence doesn't allow re-uploading it. Recommended: add it to `.gitignore` next to `Custom Map Skin/`.
5. **Point `CLAUDE.md` at the new copy.** It calls the old 2.8.2 copy authoritative. Recommended: change it to `current daylight ui/` (API 1.32).

## 14. Where chunk 1 differs from the plan

Choices made while building. Nick can overrule any of them.

- **A price floor beats everything**, also when your own auction is already the cheapest (§4.2 let DaylightUI's price stand).
- **The Rules tab stays** when selling rules are switched off, because the Expired list lives there.
- **Price history length is one setting for the whole account**, not per DaylightUI profile (§9), so one character's shorter setting can't delete history that all of them share.
- **Old vendor prices aren't copied.** They include limited-stock items. Vendors are learned again by visiting them.
- **The data copy repeats** at each login while the old addon is still on, and closes at the first run with it off.
- **The market is asked for by a chat line** and set with `/coffers market` or in the options, per character.
- **Old rules on items and item types stay active** after the copy. The old plain *Match the market* default isn't carried over.
- **Repost skips an item** until the mailbox was opened after its auction ended, so stock that never expired isn't posted. Each Expired line has an x to remove it.
- **No automatic price searches** while the game's own auction window is in use.
- **Shopping tab** on or off needs a `/reload`.
- **Crafting a listed recipe** takes one off its count. An item added by hand means "buy this many more".

## 15. Chunk 3: the full Ledger (version 0.3.0, approved by Nick on 2026-12-25)

Asked for after trying 0.2.0 in game. The views, extras, savings goal and entry editing were picked by Nick on 2026-12-25. The archive answers his questions about the limit. One chunk, one checklist.

### Views

Buttons at the top of the Ledger: **List, Graph, Days, Items, Characters**. The range, the character choice (whole account or one) and the source filter apply to all of them.

- **List:** today's page. **Fix:** with "Only: Auction sales" on, the bars and the earned and spent line still counted everything. They will follow the filter.
- **Graph:** one large chart, either earned and spent or gold over time, by day, week or month. A click on a bar opens those days in the List.
- **Days:** one line per day, week or month with earned, spent, net and the biggest source. A click opens its entries.
- **Items:** starts empty. You add the items you want to follow, with a search box, a Shift-click, or a right-click on an entry. Each shows how many were bought and sold, earned, spent and the difference. Adding one counts its past entries too, the archive included, and from then on its totals are kept for good.
- **Characters:** one line for each, with gold on hand, earned, spent and net.

### Extras

- **Search** by item, player, quest or note, and a **smallest amount** to hide small entries. Totals always count everything, and a line says how many entries are hidden.
- **Group small loot:** loot from the same hour and zone is one line that opens up. On by default, with a switch.
- **Zones:** new entries save their zone. The totals on the right switch between Sources and Zones. Older entries have none and count as "Not recorded".
- **Gold per hour** for this session. A `/reload` doesn't restart it, a new login does.
- **Compared with before:** this range against the one just before it, shown only when the ledger covers both.
- **Fix or note an entry:** right-click to move it to another source or add a note. The day's totals follow. The amount can't be changed, so the ledger still adds up to your real gold.
- **Savings goal,** on the Overview: an amount, a name, and one character or the whole account. It shows how far along you are and about how many days are left, going by the last 14 days.

### How many entries are kept

- **The limit** is per character, 1,000 to 50,000, default **10,000**. It sits in the options next to the price history.
- **Past the limit, entries are archived, not dropped.** They are packed 1,000 at a time into one short text. In a test with made-up entries that came to about 10 bytes each, so a year at 300 a day is about 1 MB for each character.
- **Packed entries don't slow your character down the way kept ones do.** They stay packed until you ask, so the game only reads a few long texts at login.
- **Load older** at the end of the List opens the newest 5,000 archived entries, and again for the next 5,000. They are let go when you close the window, so it's a fresh choice every time. Loaded entries can be read, searched and copied, not changed.
- **How far back:** 3 months, 6 months, 1 year, 2 years or forever. Default **1 year**. Totals by day are always kept for good.
- **Raising the limit** takes the newest archived entries back out, up to the new limit, and they then load as normal. **Lowering it** archives the extra ones. Neither loses anything.
- If the game can't pack or unpack something, those entries stay as they are and the page says so. Nothing is deleted because of a fault.

### Decided after the review (Nick, 2026-12-25)

- **A limit for the whole account:** all characters together keep up to 60,000 entries. Past that, the oldest entries of the characters you aren't playing are archived first. The game loads the saved file as one piece of Lua, which can't hold more than 262,143 different values, and every entry has a time of its own. Archived entries are 1,000 to a text, so they hardly count, and loading them never puts them back into the file.
- **The savings goal for all characters** counts the characters on the auction house it was set on, wherever you look at it. Picking who saves again in its box moves it to the one you're on.

### Built on

`C_EncodingUtil` (`SerializeCBOR`, `CompressString`, `EncodeBase64` and back), in Blizzard's docs for this client and used by its own Cooldown Manager settings. `GetRealZoneText` for the zone. The saved data moves to version 2, with a migration for what's there now.

### What to try

Every view with each range, one character and all, and each filter. The limit set to 1,000 with more entries than that, then raised again. Load older, close, open. Grouped loot opened and closed. Move an entry and check the day's totals and "Balanced". A goal for one character and for the account. Saved data size, and login time before and after.
