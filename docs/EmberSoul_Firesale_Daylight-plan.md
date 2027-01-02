# EmberSoul Firesale (DaylightUI plugin): draft plan

Owner: Nick (CurseForge **ExGadris**). Written 2026-12-31. **Draft for review: nothing is built.** Build chunks signed off 2027-01-01 (§14), with their six decisions (§14.6). Name chosen 2026-12-31: **EmberSoul Firesale**, "the plugin" or "Firesale" below.

**Identity** (matching Coffers): folder and `.toc` name `EmberSoul_Firesale_Daylight`; `## Title: EmberSoul Firesale (DaylightUI Plugin)`; `## Category: DaylightUI Plugins`; logo: the EmberSoul flame, the same `Media/logo.png` as Coffers (Nick's brand art); saved table `EmberSoulFiresaleDaylightDB`; chat command `/firesale`, plus `/fs` only when no other addon has it (the way Coffers adds `/cof`); GitHub repo `Bruhalla-Forge/Embersoul-Firesale-DaylightUI-Plugin` (created 2026-12-31, still empty), added as a submodule at the path `EmberSoul_Firesale_Daylight` once it has its first commit (the way Coffers' repo `embersoul_coffers_daylightui_plugin` sits at `EmberSoul_Coffers_Daylight`).

**EmberSoul rule (Nick, 2026-12-31, for every EmberSoul plugin):** each plugin works on its own unless its first plan says otherwise. They are meant to complement each other and should use each other's features. Any option that needs another EmberSoul plugin works only when that plugin is installed, and says so (greyed, "needs EmberSoul Coffers") when it isn't. Firesale does **not** require Coffers: it uses Coffers' prices when Coffers is there, and DaylightUI's auction prices when it isn't.

**Decisions settled 2026-12-31:** see §16. The setup, What's new and conflict parts (§11, §12) were added that day from Nick's answers.

Pictures: `_ref/coffers-offline-runner/out/selling-mockups-1.html` (drawn in the same look as the Coffers mockups; name and logo added 2026-12-31).

How this was made: four researchers read Coffers, DaylightUI 3.5.2, Blizzard's Forever UI source (1.60.1, build 71619) and Scrap2's selling code; three designers pitched from different angles; a critic checked every idea for whether the game allows it and whether Blizzard's policy does. Scrap2 was read for reference only: nothing of its code, art or text is used.

## 1. What it is

A DaylightUI plugin with a Coffers-style window where you decide what leaves your bags at a vendor, and why:

- mark single items to sell, or never to sell;
- sell whole kinds of items by rules (quality, type, item level, binding, vendor value, auction price…);
- sell greys automatically;
- repair, with what DaylightUI's repair can't do;
- an **Always sell** category: each item goes to the auction house when that pays enough more than a vendor, and is vendored otherwise, using Coffers' prices;
- your own categories, each with its own rules and its own action.

And it **keeps selling until it's done**, without closing and reopening the vendor.

## 2. What already exists, and what is left for us

**DaylightUI 3.5.2 already does part of this** (read from its code, not tested in game):

| Already there | Where | Default |
|---|---|---|
| Sells its Junk group when a vendor opens, one item every 0.15 s, no limit | `DaylightUI_Bags/Junk.lua:210-263` | on |
| Alt-right-click "Sell as junk" on one item, and "Lock" (never sold) | `DaylightUI_Bags/Categories.lua:713-806` | — |
| Protect equipment-set items | `Categories.lua:724-739` | off |
| Repair when a vendor opens, guild funds optional | `DaylightUI/Npc/Repair.lua` | on, guild off |
| Its own vendor window, with a "Sell junk" button (greys only) | `DaylightUI/Npc/Shop.lua:643-654` | on |

**What nobody does yet** (DaylightUI, Scrap2 or the usual vendor addons): rules by item type, item level, binding, price or auction value; categories you make yourself; deciding auction-or-vendor from real prices; a live preview of what would sell; selling history with buy-back; anything tied to Coffers.

So the plugin **takes over junk selling** from DaylightUI (one seller, one set of safety rules) while still honouring DaylightUI's own junk marks, locks, set protection and skipped bags (a Firesale mark or item entry for that exact item overrides DaylightUI's mark or lock, §6). It **repairs by default too**; both are asked in the setup (§11).

## 3. Why Scrap2 stops after about 6

Scrap2 fires up to 12 sales in the same instant, counts the attempt rather than the sale, and never retries (`Scrap/main/main.lua:116-127`; its merchant setting is `limit = 12, safe = true`). The game appears to refuse part of a burst like that: DaylightUI paces its seller "so the vendor never refuses a burst", and other vendor addons report the same thing at around 10 per burst. That fits what you see. A second effect: under DaylightUI's vendor window, Scrap2's own "sell more" button sits on the hidden game window, so reopening is the only way you have to start another pass.

**Our seller, one item at a time:**

1. Before every sale: the vendor is still open, the cursor is empty, we're not in combat, and no bank, mail, trade or auction window is open (a sale call there would deposit, attach or trade instead).
2. Look at the bags again every step; pick the next item the rules say to sell.
3. Check it's still the same item (its ID and link), then sell it.
4. Count it only once its slot is empty or holds something else. Wait at most 1.5 s, try an item 3 times at most.
5. Wait at least 0.2 s (or your latency, if higher) before the next one. The pace is a setting.
6. Greys first, then cheapest first: if you stop early, the valuable ones are still in buy-back.
7. The game's own answers: "busy" → try again; "won't buy that" → skip it; "too far" → stop.
8. An item with a trade timer: skip it and say so; never confirm the game's question for you. Refundable items are never sold.

**No limit by default.** An option stops every 12 sales (the buy-back size), and the strip then offers **Sell 12 more (N left)**. The strip always has a **Sell** button too, as a manual retry.

Selling from a timer without a click is what DaylightUI and Scrap2 already do, so it should work. It is the first in-game test; if it fails, every batch becomes one click on the strip's button.

## 4. The window

Built like Coffers (Nick's own GPL code, so its window adapter can be reused): same size, same header, a gear that opens the matching options page, refills itself when bags or prices change, opens in combat (but never sells in combat). Three tabs: **Overview · Rules · Sold**.

### Overview: what happens at the next vendor

1. **Four boxes:** To vendor (items, gold) · To auction (items, about how much after the cut) · Kept (how many) · Repair (who repairs, durability, last cost).
2. **One notice line**, only when true: "Autoloot sells junk: you chose Autoloot, so ours is paused" · "You gave junk selling back to DaylightUI" · "No recent prices: Always sell items wait for one".
3. **The list**, grouped by what will happen (To vendor, To auction, Wait: market low, Needs a price, Kept). Columns: item, count, what happens, value, which category or rule decided. Pointing at a row shows the whole reason, e.g. "Rule *Old cloth* · vendor 35s · auction usual 2g 10s, after the 5% cut and deposit beats vendor by 460%". Right-click: Always sell · Never sell · Keep… · Open its category.
4. **Kept, folded:** a count per reason (equipment set, used in a recipe, on the shopping list, refundable, DaylightUI lock, Never sell…).
5. **Drop zone:** "Drag an item here to Always sell it." The item doesn't move.

First run: the page is already filled with the greys in your bags; empty parts stay in place, grey, each with one sentence and one next step.

### Rules: categories and what goes in them

Left: categories in order, top wins (move with arrows on hover). Right: the picked one.

- Name, colour (used for its bag marker), **Then** dropdown: Vendor · Best of auction or vendor · Never sell · Keep only N.
- **When**: "All of / Any of" these conditions, each made of dropdowns and one value. "+ condition" adds a row.
- **Items** (for item lists): drag in, type a name, or Shift-click a link into the box; each can have its own "keep N".
- **Live line:** "Matches 7 items in your bags now · 1g 3s · 2 are taken by a rule above". You never write a rule blind.
- Which characters: All · Only these · All except (dropdown).

### Sold: what left your bags

- Time span dropdown: This visit · Today · 7 days · 30 days · All. Totals at the top.
- A row per sale: time, item, count, gold, category. While the vendor is open, rows still in buy-back have **Buy back**; right-click has **Buy back and Never sell**.
- If you buy back something we sold, the plugin suggests a Never sell mark (it never adds one by itself).
- Kept 30 days or 2,000 rows.

## 5. At the vendor: the strip

Our own thin bar under DaylightUI's vendor window (or the game's, when DaylightUI's is off; it follows a live swap). Shown while a vendor is open.

| What's happening | It says | Button |
|---|---|---|
| Just opened | Checking 23 items… | — |
| Selling | Selling 7 of 23 · 1g 40s, with a bar | Stop |
| Stopped at 12 (only with that option) | Sold 12 · 4g · 11 left | Sell 12 more |
| Auto-sell is off | 23 to sell · 4g 12s | Sell |
| Done | Sold 23 for 4g 12s · 6 kept for the auction house · 1 skipped | — (click opens Sold → This visit) |

Pointing at it lists what was sold, what's left and why anything was skipped. On closing the vendor, one chat line (can be switched off): "Sold 23 for 4g 12s · 6 kept for the auction house."

## 6. The rules engine

One function decides every item, and the seller, the preview, the bag markers and the tooltip all read that one answer. So the preview is exactly what will happen.

**Order, first match wins:**

1. **Never sold:** always, whatever you set: no vendor price · refundable · trade timer · quest item. While switched on (both start on, and a mark can't beat them): equipment set (ours, and DaylightUI's set protection) · a bag you've set to skip junk selling (decision 4, 2027-01-01).
2. **Firesale naming the exact item:** your marks, and items listed by name in a category. This beats your own broad Keep rules and DaylightUI's junk marks and locks (Nick: "a rule for an item in Firesale would override it"), with a warning chip in the preview when a rule or a DaylightUI lock disagrees.
3. **DaylightUI's Junk category** counts as Junk: the player's junk pins and whatever DaylightUI (or another plugin, such as HALO's junk filters) puts in that category, asked the way DaylightUI's own seller asks, per slot. **Your own junk pins** go straight to Junk. **Items another plugin's filter put there** are first checked against the default protections (Rare and better, recipes, shopping list, appearance) and kept if one matches (decision 2, 2027-01-01). Its **locks** count as kept while "Respect DaylightUI locks" is on (it starts on). Read only, we never change them.
4. **Keep rules**, in your order.
5. **Sell rules**, in your order. "Greys → Junk" is the last one, there from the start, and can be switched off.
6. Nothing matched: **left alone**, and shown as such.

**When something isn't known yet** (item not loaded, Coffers not ready, price too old): a Keep rule counts it as a match, a Sell rule stops there and the item waits. A broad rule lower down can never sell what a rule above might have kept.

**Categories at the start:** Never sell, Always sell, Sell to vendor, Junk (greys). Only Junk is on and filled; the rest start empty. Your own categories: a name, a colour, an action, on/off.

**Protections that start on, as visible Keep rules** (switch any off): Rare and better, unless a rule or mark names the item · used in one of your known recipes (Coffers; vendor reagents and dusts included) · on your shopping list (Coffers; keeps up to what the list still needs, accepted alternatives included, and everything of an item you added by hand) · appearance not collected yet, white and better only: grey gear still sells as junk (§14.6 decision 7; if the game answers it reliably in Forever, see tests).

**Conditions:**

| Condition | From |
|---|---|
| Quality is / at most / at least | the game |
| Type and subtype (Armor › Cloth…), several at once | the game |
| Slot | the game |
| Item level below N | the game |
| N or more levels below what I wear there | the game (test) |
| Armour I can't wear (our own 60-era table: mail and plate from 40) | the game + our table |
| Soulbound / BoE not yet bound | the game |
| Vendor value each or per stack above / below | the game |
| Part of an item set · name contains | the game |
| Auction price above / below X (usual or lowest) | Coffers |
| **Auction pays less than the vendor after the cut** (your "sell if AH is under vendor") | Coffers |
| Coffers' advice is Vendor / Auction / Wait / Disenchant / Keep | Coffers |
| Sells fewer than N a day · nobody lists it | Coffers |
| I own more than N (bags / with bank / all characters) | Coffers |

### Always sell: auction or vendor

The default follows **Coffers' own advice**, so it agrees with Coffers' tooltip: usual price, minus the 5% cut and the deposits you'd expect to lose, against the vendor, with Coffers' margin (20% unless you changed it). **If you set Firesale's own margin, that is used instead** (Nick: Coffers' advice by default, your own margin once you set it). **Without Coffers** (needs EmberSoul Coffers, §9): DaylightUI's last-seen auction price, the 5% cut, and Firesale's own margin (20% to start); the "Coffers' advice" choice shows greyed with "needs EmberSoul Coffers".

- Auction pays enough more → **To auction**: kept at the vendor, listed in the window and at the auction house.
- The market is unusually low right now → **Wait: market low**: kept.
- Otherwise → **To vendor**: sold.
- No recent price → **Needs a price**: kept until Coffers has one (greys always vendor).
- Bound → vendor.
- Coffers says **Disenchant** (you or an alt would get more by disenchanting): kept, with "your alt X can disenchant this for ~Y" (Nick, 2027-01-01).
- Coffers says **Keep** (used in a recipe): an Always sell item beats that Keep rule (decision 7), so Coffers' answer without the recipe protection decides.
- **Price age:** a DaylightUI-only price takes the last full scan as its age; the age test only stops an item going To auction or Wait, it never turns a Vendor answer into Needs a price (2027-01-01).

Options (dropdowns): compare with Coffers' advice / usual / lowest now / the lower of the two · margin: follow Coffers (default) / 10 / 20 / 50 / 100% (picking a number is "your own margin") · a price older than 1 / 3 / 7 / 14 days counts as none.

**We never post auctions ourselves:** the game requires a click per post (`C_AuctionHouse.PostItem` is restricted), and DaylightUI's Sell tab with Coffers' rules already posts one per click. Chunk 2 makes Coffers aware of our "To auction" list (§9).

### Marking items

There is no way for a plugin to add rows to DaylightUI's Alt-right-click menu, so: drag onto the window; right-click a row in our window; key bindings "Always sell / Never sell the item under the mouse" (no keys set by default); Shift-click a link into the add box.

## 7. Bags, tooltips, keys

- **Bag markers** (DaylightUI's bag paint, works in bank and alt views too): one small corner sign — coin = will be vendored, tag = to auction, shield = kept by us. New art, made fresh. Option: dim what will be sold.
- **No "Will be sold" bag group:** DaylightUI gives plugin groups priority, so greys would leave its Junk group.
- **Tooltip lines**, each with its own switch: what happens · why · auction vs vendor (hidden when Coffers' own advice line is on, so it isn't said twice) · keep N · why it's kept · the key hint.
- **Key bindings** (none set by default): mark Always sell, mark Never sell, open the window, the strip's button (Sell / Sell more / Stop).
- **Data text** for DaylightUI's info bars: "23 to sell · 4g 12s"; click opens the window.

## 8. Repair

Default: **Firesale repairs**, asked in the setup (§11), and it takes over from DaylightUI with `me.Override("NPC","autoRepair",false)`. It adds what DaylightUI lacks: only below a durability you pick, a spending cap, guild funds first (where Forever allows them). The Repair dropdown: this plugin / DaylightUI / nobody; "Nobody" turns both off.

Found in research: DaylightUI's "Repair automatically" row has its own get and set, so **DaylightUI's options do not show that we hold it** (unlike junk selling) and the public `SettingInfo` can't name a holder. Our own options page, the Overview box and the conflict popup say who repairs instead. DaylightUI only repairs where its vendor module is on (and per character); the setup doesn't offer "DaylightUI repairs" where it wouldn't.

## 9. With Coffers

Coffers has no way for another addon to ask it things today; everything is private. Reading its saved file directly would lose its "usual price" logic and break whenever its layout changes. So **Coffers gets a small, read-only public table built into Coffers itself**, `EmberSoulCoffersAPI`, in its next release (nothing separate to install). **That is a change to Coffers**, and Nick's Coffers chat builds the Coffers side. Firesale doesn't wait for it: without it (or without Coffers) every Coffers feature below shows greyed with "needs EmberSoul Coffers", and prices come from DaylightUI.

Going the other way, Coffers features that use Firesale (the Sell tab skip and the "ready to post" row) **work only when Firesale is installed**, and say so when it isn't.

Version 1 (chunk 1): is it ready · advice for an item · usual / lowest / listed / sold a day · vendor value · cut · deposit · disenchant value and who can · used in my recipes · on my shopping list · how many I own · tell me when prices change.

What that gives the plugin, chunk by chunk (chunk 1 is built as 1A and 1B, §14):

**Chunk 1**
- Always sell decided the same way as Coffers' tooltip.
- The Coffers conditions in §6.
- Never selling what you craft with or shop for.
- **Vendor sales with their items in Coffers' ledger** (today Coffers only knows the money): we measure the real gold change of each confirmed sale and hand it to Coffers. Needs one more call in Coffers' ledger.

**Chunk 2 (new ground)**
- **Came back from the auction house twice:** vendor it (a setting), from the expired letters Coffers already records. New Coffers call.
- **Price drift:** "the auction would pay 4x: move to Always sell?" and "was worth auctioning, now vendor it". A chip on Overview, one click.
- **To-auction list at the auction house**, and a Coffers "What to do now" row: "6 Always sell items ready to post · ~38g". New Coffers call.
- **Coffers' Sell tab skips items we'd vendor** (a Coffers rule "Always sell" that asks us). Agreed; a Coffers option that needs Firesale installed.
- **Vendor bargains:** at any vendor, a small badge on items it sells well under their auction price that do sell ("Vendor 50s · auction usual 4g · ~3 a day"). Information only.
- **Restock** by one click: "200 Jagged Arrows, 5 Thread · 1g 4s", from standing "keep N" rules and your Coffers shopping list. Buying automatically on opening is only an option if the in-game test allows it, off by default, with a gold ceiling.
- **Keep N across all characters** (Coffers knows what alts hold).
- **Keep N free bag slots:** when bags are fuller, vendor the least valuable "To auction" items. Off by default.
- **Bags full:** a small note naming your least valuable items by Coffers value. Information only.
- **Share rule sets** as readable text (export / import), handy for the guild.

**Later, only if you want them after chunk 2:** mail items to an alt (attach only; you press Send), bank deposits, splitting stacks for "keep N", one-click delete in the bags-full note.

## 10. Settings and saved data

Settings live on the DaylightUI options page (no pop-ups in the window); the gear opens the page for the tab.

| Page | Setting | Default |
|---|---|---|
| Selling | Who sells junk: this plugin / DaylightUI (saved in Firesale's own account-wide table, not the DaylightUI profile: decision 3) | this plugin |
| | Sell when the vendor opens | on |
| | Stop for a click: never / every 12 sales / before anything worth over X | never |
| | Pace: safe 0.25 s / normal 0.2 s / fast 0.15 s | normal |
| | Order: greys first then cheapest / cheapest first | greys first |
| | Chat line when the vendor closes | on |
| | Always show the strip | off |
| Protection | Equipment sets · skipped bags (marks can't beat these) · respect DaylightUI locks (marks beat them) · Rare and better unless named · used in my recipes · on my shopping list · uncollected appearances (Keep rules, marks beat them). Not switches: no vendor price, refundable, trade timer, quest item (decision 4) | all on |
| Always sell | Compare with · margin · price too old after | Coffers' advice (DaylightUI's price without Coffers) · follow Coffers (20% without Coffers) · 7 days |
| Repair | Who repairs: this plugin / DaylightUI / nobody (account-wide, like who sells) · below durability · guild funds first · spending cap | this plugin (asked in setup) · always · off · off |
| Bags and tooltips | Bag markers (each sign) · dim what sells · each tooltip line · hide our line when Coffers says the same | on · off · on · on |
| General | Setup guide (reopen) · What's new (reopen) · Other addons: who does which job | buttons · buttons · as chosen in setup |

**Saved:** behaviour settings in the DaylightUI profile; categories, rules, marks and sale history in our own account-wide saved table (a profile switch must never wipe your rules). The table carries a version number from day one, and every later change migrates it without losing anything.

## 11. First-run setup and What's new

Both are asked for by Nick for **Firesale and Coffers alike**; Coffers' versions are built in the Coffers chat, to the same design.

### The setup guide (the intro)

The concept follows Scrap2's first-run intro (read for reference only, nothing copied): it opens by itself once, asks the few choices that matter first with working defaults, then shows the one thing to learn, and it can be replayed. All wording and pictures are ours.

It is **DaylightUI's own plugin setup guide** (`me.AddInstaller`, in DaylightUI's setup window and look), registered once DaylightUI reports login (so `me.InstallerSeen()` can tell a new player from an updater), shown once per account, reopened by `/firesale setup` and a button on our options page and on DaylightUI's Plugins page. Pages:

1. **Your junk, handled:** what the greys in your bags are worth now; who sells junk: Firesale (default) or DaylightUI.
2. **Who fixes your gear:** Firesale (default) / DaylightUI / nobody; guild funds first (off; hidden without guild repair); only below durability.
3. **How the sale runs:** sell everything (default) or stop every 12 (the buy-back size); sell when the vendor opens; the chat line.
4. **What never leaves by accident:** Rare and better, used in your recipes, on your shopping list (these two "need EmberSoul Coffers" when it's missing), plus one line listing the fixed protections.
5. **Other addons doing the same jobs:** only when §12 finds any: one choice per job, "Firesale or <addon>".
6. **Always sell:** how it picks auction or vendor, one worked example, and a button that opens the Firesale window.

**Closing it with X keeps the defaults** (Nick): Firesale takes over junk and repair as above and prints one chat line naming `/firesale setup`. Because DaylightUI's guide skips its finish step on X, the takeover is applied from our saved choices at login and whenever they change, never from the guide's buttons. On characters whose DaylightUI setup was skipped, DaylightUI doesn't show plugin guides by itself, so the same chat line appears there.

### What's new

A popup of our own in **DaylightUI's What's new look**: a banner, a version line, a large headline, two or three feature cards (a picture, a title, a sentence, and a switch or button where it helps), and one Done button. Built only from DaylightUI's promised style calls (window skin, text, buttons, card colours, accent, the fade-in), so it follows the player's DaylightUI style and repaints on `StyleChanged`. **The banner art is ours** (the EmberSoul flame; DaylightUI's banner art is not used).

- Shown once per version worth announcing, account-wide, after login; waits while DaylightUI's own setup or What's new is up, while in combat, and after our setup guide. New players get the setup guide instead.
- Done marks it seen; X shows it again next login (like DaylightUI's own).
- Reopen with `/firesale whatsnew` and the options button.
- The content per release lives in one table in our code, written with the release's changelog.

## 12. Other addons doing the same jobs

Nick's ask: detect plugins and addons that override or do what Firesale (or Coffers) uses, and **ask during the setup which one to use**. Reviewed 2026-12-31 from the files Nick supplied in `refs/`: **Daylight Autoloot** and **HALO** (below).

**Glowey's addons are left out entirely** (Nick, 2026-12-31) until Glowey gives permission: their author notice asks AI assistants not to use them as a reference for another addon. Nothing from reading them is in this plan. If Glowey agrees, they get their own review then.

**What DaylightUI tells us** (read from its code, not tested):
- `me.Override` is first come, first served: the first plugin to hold a setting keeps it; a second one gets nothing back and DaylightUI prints a line. Any later write drops the hold, and `SettingChanged` reports who did it (`player`, `plugin:<name>`, or a profile change).
- For junk selling `SettingInfo("Bags","sellJunk").heldBy` names the holder; for repair there is no public answer (§8).
- There is no promised way to list other plugins or what they paint, and no promised question dialog: the "which one" question is drawn by us, in the same look as What's new.

**How we find them, in layers:**
1. **Our holds:** one Override per job. No handle back means someone else holds it: name them and ask.
2. **Losing a hold:** on `SettingChanged`, if the player took it back, stand down and remember that choice; if another plugin took it, stand down and ask. At every vendor visit we also check the setting still reads ours.
3. **A list of known addons**, checked before the first vendor visit: each entry has its folder name, the job it does, a read-only check of whether that option is actually on in it, and where to turn it off. Installed is not the same as selling: we ask only when its option is on. Seed: Daylight Autoloot, HALO (details below). **Scrap2 is left off** (Nick, 2027-01-01: Firesale isn't meant to be compatible with it); if a player runs both, only the safety net (layer 4) notices. Later candidates, each only after its files are reviewed: Leatrix Plus, ElvUI, Vendor, Dejunk, Peddler, "Forever Haggle".
4. **A safety net for addons not on the list:** while a vendor is open, watch for sales and repairs we didn't start and find which addon made them. It can't stop the first sale and may misname an addon, so it only offers the question; it needs an in-game test.

**What the question can do:** "Firesale or <addon>" per job (junk selling, repair, bag markers where they clash).
- **Choosing the other addon** pauses that job in Firesale, and the Overview says so.
- **Choosing Firesale**: the main button is **Show me the setting**. It opens DaylightUI's options window at the other addon's page, scrolled to that toggle and flashing it (`API.OpenOptions(page, setting)`, or `"plugin:<name>"` for its whole section); the player flips it. We never write another addon's settings. If the page isn't there (renamed in an update), one line says where to find it. Disabling the other addon entirely (a reload, on the player's click) is the last resort.
- The choice is saved and shown under Options > General; the question comes back only if the other addon's option is switched on again.

### Daylight Autoloot (reviewed; no licence file, read with Nick's permission)

**The real clash.** It has its own seller: 0.12 s after a vendor opens it sells every candidate in one go (no pacing, no retries, counted by attempts). It knows nothing of Firesale's marks, Keep rules, DaylightUI pins or skipped bags. Three separate switches, all **on by default**:

| What it sells | Its setting (scope `DaylightAutoloot`) |
|---|---|
| Greys with a vendor price | `autoSellJunk` |
| Greys and junk whites above a vendor value | `autoSellHighVendor` together with `vendorPriceEnable` (`vendorPriceSilver`, 50 to start) |
| Whites it force-looted (can be trade goods or gear) | `autoSellForcedWhite` |

- **Detect:** the addon is loaded, then read each switch through DaylightUI's settings. A missing answer (its module switched off in DaylightUI) still means it sells with its defaults, so treat it as on. Re-check on `SettingChanged` for its scope and at every vendor visit.
- **The question** lists only the switches that are on, with **Show me the setting** for each. Its own "use DaylightUI instead" button turns off only the first switch; ours names all three.
- **If the player keeps Autoloot selling:** Firesale's automatic selling pauses (it can't protect anything while a second seller empties the bags in one go), the strip says why, and the Sell button still works by hand. Firesale's own Keep rules show a warning on items Autoloot would sell.
- **Its overlap window** offers buttons that change DaylightUI's `Bags.sellJunk`. While Firesale holds that setting, a change there is a hold lost to the player (layer 2), handled as such.
- **Bag markers:** it draws one 13 px corner icon per slot (gavel for auction profit, coin for high vendor value, sack for "will auto-sell"), top right by default. Its coin means "worth a lot to a vendor", ours "will be vendored". So Firesale's corner is a setting, and never top right while Autoloot's markers are on.
- **Click guard:** at a vendor it blocks clicks and drags on its gavel items in DaylightUI's bags. Those are the items Firesale would send to auction, so dragging them onto our drop zone won't work there; the key binding and right-click in our window still do. We don't re-register their buttons.
- **Tooltip lines:** "Auto-sell at vendor" and "AH profit" lines can contradict ours; our "what happens" line notes it when Autoloot will sell the item.
- **Popups:** its What's new (about 2 s after login), a price-source dialog and its overlap window. Our setup and What's new wait while any of them is shown.

### HALO (reviewed; MIT)

HALO sells nothing on its own and has no repair. What matters:

- **Junk filters feed DaylightUI's Junk category:** unusable soulbound gear, items the auction pays little more than a vendor for, old food and bandages (`Bags` settings `haloClassJunk`, `haloValueJunk`, off by default). Its card says DaylightUI's "Sell junk automatically" sells them; with Firesale holding that job, **Firesale sells them**, because it asks DaylightUI's Junk category per slot (§6 step 3). Rare-and-better protection still keeps some of that gear; the preview says why.
- **Right-click a bag category heading at a vendor** sells the whole group (`Bags.haloCategoryRightClick`, off by default). It is the player's own action, so it is on the known list as "by hand only": the safety net (layer 4) doesn't raise the question for it. It bypasses Firesale's rules; Firesale records those sales in Sold when it sees them.
- **Hidden bag groups:** the player can hide groups, Junk included. Firesale scans bag slots, never the drawn layout, and the preview lists hidden items too.
- **Crafting plan "buy missing materials" button** in the vendor window footer: overlaps chunk 2 restock. Restock counts bags at the moment of the click, so nothing is bought twice.
- **Upgrade arrows** on bag slots and vendor tiles (bottom right, on by default): Firesale's marker and the later vendor-bargain badge avoid that corner.
- **Vendor page filters** hide or grey tiles in DaylightUI's vendor window: vendor-bargain badges can't show on hidden tiles (fine).
- **Its Data Tooltip** adds price, vendor and disenchant rows and hides the game's sell price line: our auction-vs-vendor line can sit beside it; an option hides ours when HALO's rows are on.
- **Its gold-rate tracking** only observes; Firesale's sales are simply counted there too.

**For Coffers** (Nick's Coffers chat): HALO's profession profit price sources, when one is picked, bypass Coffers' price choice in the profession window; its Data Tooltip silences DaylightUI's price lines and adds disenchant and used-in rows that repeat Coffers'.

**Decided 2026-12-31:** the Glowey-free list above. **Decided 2027-01-01 (decision 1):** while Firesale sells junk, DaylightUI's two manual "Sell junk" buttons (vendor window and bags window) sell by Firesale's rules, through our fail-safe wrapper, and DaylightUI gets them back if Firesale turns itself off. The game's own "Sell All Junk" button, which DaylightUI's vendor button also falls back to, is greyed while it would sell something Firesale keeps (the way DaylightUI greys it for its locks).

## 13. What it hooks, and how safely

- **DaylightUI's documented plugin API:** registration, options pages, `StyleChanged`, bag paint, tooltip lines, data text, `Override` (to hold `Bags.sellJunk` and, when chosen, `NPC.autoRepair`), the vendor window frame, its public auction prices (the fallback when Coffers is missing).
- **DaylightUI internals, read only and guarded:** its junk marks and locks; the window adapter we reuse from Coffers.
- **The game:** selling, buy-back and repair at an open vendor; container and item facts. None of these return secret values; no combat data decides anything (selling only waits for combat to end).
- **Other sellers or repairers:** handled by the question in §12; we never touch their settings. Scrap2 isn't supported alongside Firesale.
- **The Coffers fail-safe pattern:** every part can turn itself off and hand everything back, with one chat line. DaylightUI must keep working whatever the plugin does.

## 14. Build chunks (signed off by Nick 2027-01-01)

Written from the settled plan by three planners with different angles (fewest chunks, riskiest first, code dependencies first), merged, then checked by a completeness critic and a feasibility critic that checked the API facts against `refs/DaylightUI/API.md` and the Forever 71619 UI source. Their fixes are folded in below. The decisions they raised are in §14.6.

| Chunk | What you get | About | Release |
|---|---|---|---|
| **1A: Firesale at the vendor** | selling, the strip, repair, bag markers, tooltips, mark keys, options, the setup guide, the other-addons question | 8,500 lines | test build only (it has no window) |
| **1B: the window** | Overview, Rules, Sold with buy-back, the full conditions list, data text, What's new | 6,500 lines | **first CurseForge release**, version 1 |
| **2: with Coffers** | the §9 chunk-2 extras, restock, sharing rule sets | 3,800 lines | 0.2.0, with a Coffers release |
| **3: only if you want it** | mail, bank, stack splitting | 1,300 lines | 0.3.0 |

About 4,000 of those lines are reused from Coffers, your own GPL code: Core, parts of the DaylightUI adapter, the window kit, the Options, Openers, Tooltip and Bindings patterns.

**Why version 1 is two chunks, not one.** A single chunk would be about 15,000 lines of Lua going into the game untested, with nothing to parse it first. Also, 1A holds 14 of the 18 untested behaviours, and several of their fallbacks change what the window has to draw. One click per batch changes the strip and the Overview. Pins-only junk changes the Kept reasons. A failed repair hold changes the Repair box, and a failed setup guide means our own setup window. Building the window on an engine that hasn't been confirmed would mean reworking both at once. The setup guide and the other-addons question stay in 1A, not in a third chunk: taking junk and repair by default is only safe with the question there beside it. The tooltip lines let you check every decision the engine makes before the window exists.

**Chunk 2 is a real boundary:** three of its items need Coffers calls that don't exist yet, and the rest need EmberSoulCoffersAPI v1 live and confirmed. Chunk 3 is optional, as the plan already says.

### 14.1 Before 1A starts

1. **The six decisions in §14.6**: settled 2027-01-01.
2. **The EmberSoulCoffersAPI v1 contract, written down.** I draft the Firesale side as a short spec (the calls, their answers, the ledger hand-off) for your Coffers chat to build against. Written 2027-01-01: [EmberSoul_Coffers_Daylight-api-v1-spec.md](EmberSoul_Coffers_Daylight-api-v1-spec.md). It also has to tell Coffers not to record its own money-only line for a sale Firesale reports, or vendor income counts twice. Firesale doesn't wait for Coffers' release, only for the agreed contract.
3. **The API check.** Fetch the latest forever UI source. Check every game call 1A uses against Blizzard's generated docs for the live build (GetMouseFoci for the mark keys, the tooltip data for trade timers, C_TransmogCollection, guild repair, the buy-back calls).
4. **An offline check.** Coffers' offline runner (`_ref/coffers-offline-runner`) loads the addon in the real DaylightUI 3.5.2. It gets vendor, buy-back and repair mocks so syntax and load-order errors are caught before handover. It can't show vendor refusals, taint or Forever's real answers; only the game can.
5. **The repo.** The first commit goes to `Bruhalla-Forge/Embersoul-Firesale-DaylightUI-Plugin` at the 1A handover. The workspace then adds it as the submodule `EmberSoul_Firesale_Daylight`.

### 14.2 Chunk 1A: Firesale at the vendor

**After it:** there's no Firesale window yet, but everything else works:
- On first login, Firesale's setup guide in DaylightUI's setup window asks who sells junk and who repairs, how the sale runs, what is protected, and which addon does which job when Daylight Autoloot or HALO would do the same.
- At any vendor, Firesale sells greys, DaylightUI's Junk category and anything marked Always sell. It sells one item at a time to the end, never sells a protected item, and repairs the way you chose.
- The strip shows progress. Bag markers and tooltip lines say what will happen to every item and why, and the mark keys work on the item under the mouse.
- Every setting is on DaylightUI's options pages, and every confirmed sale is recorded for the Sold tab in 1B.

**Builds:**
- **Seller (§3):** all eight steps: the checks before every sale, a fresh look at the bags each step, the same-item check, counting only confirmed sales, the pace, the order, the game's three answers, trade-timer and refundable items. No limit by default. "Stop every 12 sales" with **Sell 12 more (N left)**, and "before anything worth over X". The strip's Sell button as a manual retry. Each confirmed sale's real gold change is measured and recorded (time, item, count, gold measured or estimated, category or rule, character, vendor visit), kept 30 days or 2,000 rows. That record is fixed now, so 1B needs no migration.
- **Strip (§5):**
  - all five states, docked under DaylightUI's vendor window or the game's, and it follows a live swap;
  - the hover list;
  - "Always show the strip";
  - the switchable chat line when the vendor closes.
  - (The Done state's click arrives with the Sold tab in 1B.)
- **Engine (§6):**
  - the one decide-this-item function, in the order §6 sets (with decisions 2 and 4);
  - unknown values: a Keep rule counts them as a match, and a Sell rule waits;
  - an answer cached per slot, refreshed on bag or price changes.
  - The full category model: name, colour, action (including Keep only N), on/off, All of / Any of, item entries with keep N each, which characters. 1A stores and obeys all of it; the editor comes in 1B.
  - The four starting categories, and the default protections as visible Keep rules.
  - Always sell with its outcomes and options. Without Coffers, "Wait: market low" never shows, and the Compare with choices that need two prices are greyed with "needs EmberSoul Coffers".
  - A mark is stored as an item entry in the Always sell or Never sell category, so there is one store, and the Rules tab in 1B shows the same entries.
- **Conditions (start):** the conditions the starting rules need: quality, the recipe and shopping-list checks (greyed without Coffers), appearance collected. The shape every condition is saved in is set here. 1B adds the rest.
- **Marking:** the Always sell and Never sell keys (no keys set by default), plus `/firesale always <link>` and `/firesale never <link>`, or with no link for the item under the mouse. If the keys fail in Forever, items can still be marked before the window exists.
- **Bags and tooltips (§7):**
  - Markers are coin, tag and shield (new art), coloured by category, with dimming as an option.
  - The corner is a setting, **top left** by default (decision 6): never top right while Autoloot's markers are on, and never bottom right, where HALO's arrows go.
  - In the bank and an alt's bags the markers mean "what would happen if it were in your bags", worked out from the item alone (no DaylightUI Junk or lock reads there), and the tooltip says so.
  - One chat line when DaylightUI's Bags module is off.
  - Tooltip lines, each with its own switch, hidden when Coffers or HALO already say the same.
  - The strip's key binding.
- **Repair (§8):**
  - Firesale holds DaylightUI's repair setting, and repairs only below a durability you pick, with a spending cap.
  - Guild funds go first; like DaylightUI, it checks the cost again after a guild repair and falls back to your own gold when the guild bank was short, counting that against the cap.
  - The Repair dropdown: this plugin, DaylightUI or nobody.
  - The last repair (cost, time, own or guild gold) is saved for 1B's Repair box.
- **Coffers bridge, Firesale side (§9, chunk 1):** a guarded reader for EmberSoulCoffersAPI v1. It decides Always sell the way Coffers' tooltip does, backs the recipe and shopping-list protections, and hands each measured sale to Coffers' ledger. Each of these shows "needs EmberSoul Coffers" until the API exists.
- **Options (§10):**
  - All six pages with the plan's defaults.
  - A **Greys → Junk** switch on the Selling page. A Protection page switch and the matching Keep rule's on/off in 1B are the same stored value.
  - When a job is paused because you chose another addon, the Selling and Repair pages say so ("paused: you chose Autoloot") and point to General.
- **Setup guide (§11):**
  - Registered with DaylightUI when it reports login; page 5 is decided there and then.
  - If one of Autoloot's popups is showing, the guide waits and we open it ourselves once the popup closes.
  - "Who sells" and "who repairs" keep their own draft on the guide's pages, applied only on Finish, so X really keeps the defaults. Both choices are saved in our own account-wide table (decision 3).
  - The chat line after X, and the same line on characters where DaylightUI's setup was skipped. Reopened by `/firesale setup`, our General page and DaylightUI's Plugins page.
  - Fallback: our own small window with the same pages.
- **Other addons (§12):**
  - All four layers, the question popup (in the What's new look, a shared frame) and **Show me the setting**.
  - When DaylightUI gives no hold back, we first check whether its Bags module is even there, and who holds the setting. A missing Bags module means there is no junk selling to take over, so no question is asked.
  - A change to a held setting with no named source (the player, DaylightUI's setup guide, a profile switch, or Autoloot's overlap buttons) counts as **taken back**. Right after a profile switch we re-apply your saved choice instead.
  - DaylightUI's repair row has no key, so "Show me the setting" for repair opens DaylightUI's NPC page and names the row.
  - Autoloot's force-looted whites can't be predicted from outside, so the note says "Autoloot may also sell force-looted whites".
  - The safety net notices sales and repairs we didn't start, and names the addon only when it can tell.
  - DaylightUI's two manual Sell junk buttons sell by Firesale's rules through our wrapper, and the game's "Sell All Junk" is greyed while it would sell something we keep (decision 1). Hooks: `me.Wrap` on DaylightUI's two button functions; `C_MerchantFrame.IsSellAllJunkEnabled` and the game button's state.
- **Fail-safe (§13):** every part can turn itself off and give back its hold, with one chat line.
- **Commands:**
  - `/firesale` (our options until 1B), plus `/fs` only if no other addon uses it;
  - `/firesale setup`;
  - `/firesale probe`, which prints the Forever facts for you to paste back;
  - a test-build-only way to replay first run (in the handover notes).

**Files:**
- **Adapted from Coffers:**
  - `.toc`, `Bindings.xml`;
  - `Core.lua` (the GPL notice, `ns.Print`, the fail-safe, events, timers, the after-combat queue, commands);
  - `Daylight.lua` (registration and guarded helpers, plus new pieces: the setting holds, finding the vendor window, bag paint, tooltip registration, OpenOptions and the setup glue);
  - `Tooltip.lua`, `Options.lua`.
- **New:**
  - `Data.lua` (saved table version 1);
  - `Items.lua` (the bag scan from Coffers' Inventory, plus new item facts);
  - `DaylightJunk.lua` (read-only view of DaylightUI's Junk category, locks and skipped bags);
  - `Prices.lua`, `Coffers.lua`, `Conditions.lua`, `Engine.lua`, `Seller.lua`, `History.lua`, `Strip.lua`, `Repair.lua`, `Others.lua`;
  - `UI/Popup.lua` (the shared popup frame), `Question.lua`, `Setup.lua`, `Bags.lua`.
- **Media:** `logo.png` (the flame, as in Coffers), and marker art made fresh.
- **Repo only, never in the zip:** `LICENSE`, `.gitattributes`, `README.md` (logo first), and `CurseForge.md` (started now).

**Tests in this chunk:**

| Test | Fallback if it fails |
|---|---|
| 30+ items sell to the end from a timer at 0.25, 0.2 and 0.15 s, with no blocked-action error | one click per batch on the strip's Sell button (and its key) |
| Closing the vendor mid-run uses or equips nothing | must pass |
| Taking junk selling from DaylightUI holds; ticking it back makes us stand down and remember it | must pass |
| Switching DaylightUI profiles while we hold both jobs: the holds come back | must pass |
| DaylightUI's Bags module off or missing: no question, no error | must pass |
| The strip docks under both vendor windows and follows a swap | the game's vendor window only, or a floating strip at a saved spot |
| Refundable and trade-timer items are skipped | recognise them by their tooltip text |
| "Appearance not collected" gives sane answers in Forever | the protection ships off, marked "not reliable in Forever yet" |
| The mark keys work over a hovered bag item, under Rich and Simple tooltips | the `/firesale always` and `never` commands (drag and right-click come in 1B) |
| Guild-funds repair exists in Forever, and a short guild bank falls back to your own gold | the option hides |
| Taking repair from DaylightUI holds (DaylightUI can't name who holds it) | say who repairs on our pages and in the question only |
| The gold change of each confirmed sale can be measured | record vendor price × count, marked as an estimate |
| DaylightUI's plugin setup guide shows for Firesale, and X keeps the defaults | our own small window with the same pages |
| The setup guide waits for Autoloot's popups | wait a fixed few seconds after login |
| Autoloot's three sell switches read correctly through DaylightUI, including with its module off | treat Autoloot as selling whenever it's loaded |
| Show me the setting lands on Autoloot's toggles, flashing | open the plugin's section and name the setting |
| Asking DaylightUI's Junk category per slot includes HALO's junk filters, and stays cheap with full bags | pins and greys only, with a note that HALO's filters need DaylightUI's own seller |
| The safety net notices sales we didn't start, with no taint, and names the addon when it can tell | rely on the known-addons list only |
| DaylightUI's two Sell junk buttons sell by our rules, the game's Sell All Junk greys while it would sell something we keep, and DaylightUI gets its buttons back when Firesale turns itself off | leave them alone, with a note on General |

**What to try in game:**

*Setup and first run*

1. **Before you start.**
   - Turn BugSack on, then copy `builds/EmberSoul_Firesale_Daylight` into your AddOns folder.
   - Have DaylightUI 3.5.2 running with its Bags, Tooltip and AuctionHouse modules on, plus Coffers 0.6.1. Coffers has no API yet, so its options should show greyed.
   - Use junk you can spare: buy-back holds only the last 12.
   - Install Daylight Autoloot and HALO.
2. Type `/firesale probe` and paste everything it prints.
3. **First login.**
   - Firesale's guide appears in DaylightUI's setup window.
   - Page 1 shows what your greys are worth and asks who sells junk.
   - Page 2 asks who repairs (guild funds are hidden if you have no guild repair).
   - Page 3 offers "sell everything" or "stop every 12".
   - Page 4 lists the protections, with the recipe and shopping-list ones marked "needs EmberSoul Coffers".
   - Page 5 appears only when Autoloot or HALO sells.
   - Page 6 explains Always sell.
   - Press Finish: no errors, one chat line at most.
4. **First run again, closed with X.** Use the first-run replay from the handover notes.
   - On page 1, switch junk to DaylightUI, then close with X: Firesale still takes junk and repair, and one chat line names `/firesale setup`.
   - Reopen with `/firesale setup`, change nothing, press X: your current choices are kept.
   - On a character whose DaylightUI setup was skipped: the same chat line.
   - The General button and DaylightUI's Plugins page also reopen the guide.
5. **The options.**
   - `/firesale` opens DaylightUI's options on Firesale's six pages.
   - In DaylightUI's Bags options, "Sell junk automatically" says Firesale holds it.
   - DaylightUI's repair row shows unticked, which is expected; our Repair page says Firesale repairs.

*Selling*

6. **The big sale.**
   - Note your gold, then open a vendor with 30+ junk items: greys, plus whites you've Alt-right-clicked "Sell as junk".
   - The strip shows "Checking…", then "Selling 7 of N" with a bar, then "Sold N for …".
   - Everything leaves, with no blocked-action error.
   - The chat line appears when you close the vendor, and its total matches your real gold change.
7. Refill and try each pace (safe, normal, fast). Tell me if any pace leaves items behind or stalls.
8. **Stopping.**
   - Close the vendor mid-run: it stops at once, nothing is used or equipped, and the cursor is empty. Reopen it: selling carries on.
   - Press Stop: it stops.
   - Walk out of range: it stops with "too far".
9. **Stop for a click.**
   - Set "every 12": it stops at 12 and offers "Sell 12 more (N left)". Press it, then try the strip's key binding.
   - Try "before anything worth over X".
   - Turn off "Sell when the vendor opens": nothing sells until you click Sell.
   - Try "cheapest first".
10. **The strip.** Turn DaylightUI's vendor window off: the strip docks under the game's window. Swap back with a vendor open: the strip follows. Try "Always show the strip".
11. **Handing junk back and forth.**
    - Tick DaylightUI's own "Sell junk automatically": Firesale stands down and DaylightUI sells at the next vendor. `/reload`: still DaylightUI.
    - Pick Firesale again on our Selling page.
    - Switch DaylightUI profiles while Firesale holds both jobs: both holds come back.

*What's kept, and marking*

12. **Protections.** An equipment-set item, a blue, a quest item, a freshly bought (refundable) item and, if you have one, a trade-timer item are all kept. The strip's hover and the tooltips say why, and nothing asks you to confirm anything. Press the Always sell key over the set item and the refundable item: both stay kept, and the tooltip names the reason.
13. **DaylightUI's lock.** Alt-right-click Lock a grey, and set one bag to skip junk selling: both are kept. Press Always sell over the locked grey: it now sells, and the tooltip says Firesale overrides DaylightUI's lock.
14. **The mark keys.**
    - Bind them (Key Bindings > AddOns > EmberSoul Firesale).
    - Always sell on a blue: "Rare and better" no longer keeps it.
    - Never sell on a grey: it's kept, with a shield.
    - Do both with DaylightUI's tooltips on Rich, then on Simple. Then try `/firesale always` and `/firesale never` with a Shift-clicked link.
15. **Switches.** Turn "Rare and better" off: a blue you can spare sells. Turn Greys → Junk off: greys stay.
16. **Always sell without Coffers.**
    - After a DaylightUI auction house scan, mark a trade good that auctions well above vendor: it's kept as To auction.
    - Mark a cheap one: it sells.
    - An item never seen at the auction house waits as "Needs a price". A grey marked Always sell still vendors, and so does a soulbound item.
    - Try margins 10, 50 and 100%, and "price too old after 1 day".
    - "Coffers' advice" and the two-price Compare with choices are greyed.
17. **Appearances.** Tell me what "appearance not collected" says on armour you know you have and haven't collected.

*Repair*

18. **Repair.**
    - With damaged gear at a repair vendor: Firesale repairs, with one chat line.
    - Set "below 50%": at 80% nothing happens.
    - Set a spending cap below the cost: no repair, and it says why.
    - In a guild with repair rights, "guild funds first" uses guild gold (or tell me the option is hidden).
    - Set Repair to DaylightUI, then to Nobody, and check who repairs each time.
    - While Firesale repairs, tick DaylightUI's own repair row: Firesale stands down. Show me the setting for repair opens DaylightUI's NPC page and names the row.

*Bags and tooltips*

19. **Bag markers.** Coin, tag and shield appear in your bags (category and plain views), in the bank and in an alt's bags; there, the tooltip says "if it were in your bags". Try dimming and the corner setting. With Autoloot's markers on, top right isn't offered, and nothing covers HALO's arrows.
20. **Tooltips.** Switch each of our lines off and on. With HALO's Data Tooltip rows on, try the option that hides our auction-vs-vendor line.

*Other addons*

21. **HALO.** Turn on its value and class junk filters: those items sell as Junk, except Rare-and-better ones (and recipe or shopping-list items), which are kept with a reason. A blue you pinned as junk yourself still sells. Right-click a bag category heading at a vendor with HALO's option on: it sells, and no question comes up.
22. **Daylight Autoloot** (defaults on).
    - The question lists only the switches that are on, and Show me the setting opens each one, flashing.
    - Choose Autoloot: Firesale's automatic selling pauses, the strip and the Selling page say why, and Sell still works by hand. The tooltips say Autoloot will sell the item.
    - Turn its switches off and `/reload`: no question. Turn one back on: the question returns.
    - Switch Autoloot's module off in DaylightUI: it's still treated as selling.
    - Autoloot's overlap-window buttons count as you taking junk selling back.
    - The setup guide waits until Autoloot's popup closes.
    - Change the choice on our General page.
23. **The safety net.** With another seller left on, open a vendor: Firesale notices the sales it didn't start and offers the question once. Tell me about any taint or blocked-action lines.
24. **Manual Sell junk buttons.** Mark a grey Never sell. Press DaylightUI's vendor-window "Sell junk" and its bags-window button: everything else sells, the grey stays. With DaylightUI's vendor window off, the game's "Sell All Junk" is greyed while that grey is in your bags, and works again once it's gone. Turn Firesale's junk selling over to DaylightUI: all three behave as before.

*Safety*

25. At a vendor, open the bank, mail or trade if you can: nothing sells. Get into a fight at a vendor: selling waits, then resumes.
26. **Changes and reloads.**
    - Turn DaylightUI's Bags module off and `/reload`: one chat line, no question, and selling still works.
    - Switch profiles on another character: marks, categories and choices are untouched.
    - `/reload` with a vendor open: the strip comes back.
    - Change DaylightUI's style: the strip and the question popup repaint.
27. If any part prints "Firesale turned … off", paste the BugSack error and check that DaylightUI still sells and repairs on its own.

**What won't be tested until 1B:** Keep only N, keep N per item, which characters, and All of / Any of are built and obeyed in 1A, but only 1B's editor can set them. Anything you can't set up (a trade-timer item, guild repair, a second plugin holding a setting) stays "built, not yet tested in game" in the handover notes.

### 14.3 Chunk 1B: the window (version 1 complete)

**After it:** you open a Coffers-style window (`/firesale`, `/fs`, a key, or the data text) and see exactly what the next vendor will do and why:
- In Rules you build your own categories from the full conditions list, with a live "matches N items" line.
- You mark items by dragging, right-clicking or Shift-clicking.
- In Sold you see every sale and buy items back.
- A What's new popup announces releases.

**Builds:**
- **The window (§4),** built on Coffers' window adapter: header, gear to each tab's options page, refills itself, opens in combat, repaints on StyleChanged.
- **Overview:**
  - the four boxes; the Repair box shows who repairs, durability and the last cost;
  - the notice line;
  - the grouped list, with the full reason on hover and the warning chip;
  - the right-click menu;
  - Kept folded into a count per reason;
  - the drop zone;
  - the first-run state;
  - a **disenchant pointer** in the reasons ("your alt X can disenchant this"), through Coffers, greyed without it.
  - From §12, the window also shows the Autoloot warnings and the drag refusal on its gavel items, HALO's hidden groups, and the paused-job notice.
- **Rules:** category order, the editor, the Items box, the live line, which characters.
- **Sold:**
  - time spans and totals;
  - Buy back, and Buy back and Never sell;
  - the Never sell suggestion;
  - HALO's by-hand sales marked as such.
  - The strip's Done click opens Sold > This visit.
- **The full conditions list (§6):** every condition in the table, the game's and Coffers', the Coffers ones greyed without the API.
- **Marking:** drag, right-click, Shift-click into the Items box.
- **Data text and the open-window key (§7).**
- **What's new (§11):**
  - our popup on the shared frame from 1A, with the banner art;
  - shown once per version, and waits for other windows;
  - X brings it back next login;
  - `/firesale whatsnew` and the options button;
  - the content table.
  - Page 6 of the setup guide gets its "open the window" button.
- Every new part registers with the fail-safe.

**Files:**
- **Adapted from Coffers:**
  - the window parts of `Daylight.lua`;
  - `UI/Kit.lua` (trimmed);
  - `Window/Window.lua`;
  - `Openers.lua`.
- **New:**
  - `Window/Overview.lua`, `Window/Rules.lua`, `Window/RuleEdit.lua`, `Window/Sold.lua`, `Window/Menus.lua`;
  - `Conditions.lua` (now complete, with our own table of armour the 60-era classes can wear);
  - `WhatsNew.lua`.
- **Media:** `Media/whatsnew-banner.png`, your brand art.
- `README.md` and `CurseForge.md` are finished for the release.

**Saved:** the window's position and last tab; the Sold time span; folded sections; dismissed suggestions; the last What's new version you've seen. The version 1 shape doesn't change, so no migration is needed.

**Tests in this chunk:**

| Test | Fallback if it fails |
|---|---|
| Buy back from our Sold tab | a hint to use the vendor's buy-back tab |
| "N or more levels below what I wear there" (rings, trinkets, two-handers, empty slots) | plain "item level below N" |
| Shift-click into the Items box (does chat also get the link?) | type the name |
| Dragging a bag item onto the drop zone marks it without moving it | right-click in the window, and the mark key |
| What's new shows once per version and waits for other windows (tried with an updater replay) | show it at the next login instead |

**What to try in game:**

*Opening the window*

1. Copy the new build over the old one and `/reload`: no errors.
2. **Ways in.**
   - Open the window with `/firesale`, `/fs`, the key, and the data text. The data text reads "N to sell · gold", shows a tooltip on hover, and opens the window on click.
   - With DaylightUI's Info Panel module off: no data text and no error.
   - Open the window in combat: it opens, but nothing sells until combat ends.
   - Each tab's gear opens the right options page.

*Overview*

3. **At a vendor.**
   - The four boxes match the strip and the tooltips, and the Repair box shows the last repair.
   - The list is grouped, and pointing at a row shows the full reason.
   - Each item on the right-click menu works, and the marker changes at once.
4. Kept is folded into counts per reason. Mark a DaylightUI-locked item Always sell: the warning chip shows.
5. Choose another addon for junk, and let prices get older than the age setting: each notice line appears, one at a time.
6. **Dragging.**
   - Drag a bag item onto the drop zone: it becomes Always sell and stays in its slot.
   - With Autoloot's gavel items at a vendor, the drag is refused and the drop zone says so; right-click still works.
   - With Autoloot selling, your Keep rules show the Autoloot warning.
7. Hide HALO's Junk group: the Overview still lists those items.
8. On a fresh character (the first-run replay), the Overview is already filled with your greys. Every empty part is grey, with one sentence and one next step.

*Rules*

9. **A rule of your own.**
   - Make a category "Old cloth": a colour, Then Vendor, When All of: Armour › Cloth and item level below 30. The live line counts the matches and the gold.
   - Move it with the arrows and watch "taken by a rule above" change.
   - Switch to Any of. The bag markers use its colour. Turn it off and on.
10. **Each condition.**
    - Try each one once and tell me about any wrong matches.
    - "N levels below what I wear" with N = 10, on rings, trinkets, a two-hander and an empty slot.
    - "Armour I can't wear" on a low-level hunter or shaman.
    - The Coffers conditions are greyed.
11. **The Items box.**
    - Add an item by dragging, one by typing, and one by Shift-clicking from your bags and from chat. Tell me whether chat also got the link.
    - "Keep 20" on a food stack: only the extra sells.
    - Try Then: Keep only N.
12. "Only these" characters with your main: the category doesn't apply on an alt.

*Sold and buy-back*

13. **Buying back.**
    - Sell 15 items, then click the strip's Done line: Sold opens on This visit, with the right totals.
    - The last 12 rows have Buy back, and the first 3 don't.
    - Buy one back from our list, and use Buy back and Never sell on another.
    - Buy one back from the vendor's own tab: Firesale suggests Never sell, and adds nothing by itself.
    - HALO's right-click category sales show as "by hand (HALO)".
    - Try every time span. `/reload` keeps the history.

*Setup and What's new*

14. `/firesale setup`: page 6's button opens the window.
15. **What's new.**
    - `/firesale whatsnew` and the options button open it in your DaylightUI style. Change the style with it and the window open: both repaint.
    - Use the updater replay and `/reload`: it appears once after login. It waits for DaylightUI's windows and Autoloot's popup, and never shows in a fight.
    - X brings it back next login; Done keeps it away.

*Release checks*

16. Loot something or run a scan with the window open: it refills. `/reload` keeps its position and tab.
17. **The release check:** a full pass on a second character (fresh login, setup, 30+ items, Sold, buy-back).
18. **Coffers section**, once the Coffers release with EmberSoulCoffersAPI v1 is installed:
    - "needs EmberSoul Coffers" is gone.
    - Always sell agrees with Coffers' tooltip, and "Wait: market low" and every Compare with choice work.
    - The recipe and shopping-list protections keep the right items, and the Coffers conditions match.
    - The disenchant pointer names the right character.
    - Coffers' ledger shows vendor sales with their items, and nothing is counted twice.

**Needs from you:**
- your 1A report, including every fallback that was taken;
- the What's new banner from the EmberSoul flame;
- approval of the first What's new cards, which I draft;
- approval of `CurseForge.md` and the changelog;
- the first public version number (0.1.0 or 1.0.0).

**If the banner isn't ready,** What's new moves to chunk 2 as a whole: the popup, the reopen button, `/firesale whatsnew`, the updater replay and its test. It doesn't ship with a worse banner, and chunk 2 is the first release updaters would see it in anyway. The question popup doesn't need the banner.

### 14.4 Chunk 2: with Coffers

Needs 1B confirmed in game, the Coffers release with API v1 (with 1B's Coffers section confirmed), and the Coffers chat's new calls.

**Builds (§9, chunk 2):**
- came back from the auction house twice → vendor it;
- price drift chips;
- the To-auction list at the auction house, and Coffers' "ready to post" row;
- Coffers' Sell tab skipping what Firesale vendors. For this, Firesale publishes a small read-only public table, a new global that needs your OK;
- vendor bargain badges, kept clear of HALO's corner and its hidden tiles;
- **restock by one click**, counting your bags at the click so nothing is bought twice beside HALO's "buy missing materials". Buying when the vendor opens only if its test passes, off by default, with a gold ceiling;
- keep N across all characters, keep N free bag slots, and the bags-full note with no delete button;
- sharing rule sets as text, with a preview and read as plain data;
- the first real What's new, for 0.2.0.

The vendor's item list is read with `C_MerchantFrame.GetItemInfo` (the Mainline call; the old `GetMerchantItemInfo` is probably gone in this client).

**Files:** `Extras/Returned.lua`, `Extras/Drift.lua`, `Extras/AuctionList.lua`, `Extras/Bargains.lua`, `Extras/Restock.lua`, `Extras/BagSpace.lua`, `Share.lua` and `PublicAPI.lua`, plus changes elsewhere. The saved table moves to version 2, migrated without losing anything.

**Tests:**

| Test | Fallback if it fails |
|---|---|
| Restock buys on our button's click with no blocked-action error | open the vendor's page at the item, with the amount to buy shown |
| Buying when the vendor opens, from a timer, stops at the ceiling | the option doesn't ship |
| Bargain badges land on the right tiles and follow when tiles are reused | the bargain shows in our tooltip line only |
| The came-back-twice count matches what really expired | the setting ships off, marked "not reliable yet" |
| Coffers' Sell tab asks Firesale without slowing down | Coffers caches our answer per visit |
| A long exported rule set pastes back in whole | split the export into numbered parts |

**What to try in game** (12 steps):
1. What's new shows the 0.2.0 cards once.
2. An item whose auction expired twice switches to To vendor.
3. A drift chip moves an item in one click.
4. At the auction house, the To-auction list and Coffers' row agree, and Coffers' Sell tab skips what we vendor. With Firesale disabled, that Coffers option is greyed.
5. Bargain badges show at several vendors.
6. Restock buys exactly the shortfall, once.
7. If it shipped, buying when the vendor opens stops at the ceiling.
8. An alt's stock counts toward keep N.
9. Keep N free slots vendors until that many are free.
10. The bags-full note names the right items.
11. Export, import, and a broken paste being refused.
12. `/reload` after upgrading: all version 1 data is still there.

### 14.5 Chunk 3: only if you want it

Mail items to an alt (attached only; you press Send), bank deposits, and stack splitting for keep N. All three are unverified in Forever and each is tested on its own: attaching from a timer, deposits with no taint, and a split that leaves nothing on the cursor. Their fallbacks are one click per item, the feature not shipping, and whole stacks only. One-click delete stays out (decision 16).

### 14.6 Decisions for these chunks (settled 2027-01-01)

1. **Manual Sell junk buttons:** DaylightUI's vendor-window and bags-window buttons sell by Firesale's rules while Firesale sells junk, through our fail-safe wrapper (DaylightUI gets them back if Firesale turns itself off). The game's own "Sell All Junk" is greyed while it would sell something Firesale keeps (§12).
2. **HALO's junk and the protections:** the default protections (Rare and better, recipes, shopping list, appearance) also cover items another plugin's filter puts in DaylightUI's Junk category. Only your own junk pins beat them (§6 step 3).
3. **Who sells junk and who repairs** are saved in Firesale's own account-wide table, so a DaylightUI profile switch never changes them. The setup guide's pages 1-2 keep their own draft until Finish (§10, §14.2).
4. **Protections:** always on: no vendor price, refundable, trade timer, quest item. Switchable, and a mark can't beat them while on: equipment sets, skipped bags. A switch that marks beat: respect DaylightUI locks. Keep rules that marks beat: Rare and better, recipes, shopping list, appearance (§6, §10).
5. **Scrap2 isn't supported** alongside Firesale (Nick: "i dont intend to have them be compatible"). It's off the known-addons list, there's no Scrap2 question or test step, and nothing of Scrap2's is read at runtime. Only the safety net would notice it (§12).
6. **Bag markers** sit top left by default (§14.2).

Settled at the 1A handover (Nick 2027-01-01, "go with your suggestions"):

7. **Grey gear and appearances:** the "appearance not collected" protection covers white and better only. Grey gear sells with the other greys, whether it reaches Firesale through DaylightUI's Junk category or through Junk (greys).
8. **DaylightUI's ItemTree keeps** are always kept, as DaylightUI's own seller keeps them, whatever the "Respect DaylightUI locks" switch says. A mark (Always sell) still beats them.
9. **When the addon you chose for a job goes away:** if it isn't loaded at login, Firesale takes the job back, with one chat line. If it's loaded but its own switches for that job are all off, your choice stays, and the Selling page and the strip say that nothing sells automatically (Sell still works by hand).
10. **Price too old (§6, Always sell):** a price older than the limit counts as none only where it would keep the item: To auction or Wait become Needs a price; a Vendor answer still sells. This is how the 2027-01-01 "scan age, keep-side only" answer is built.

Still open, later: the banner art (before 1B) · 0.1.0 or 1.0.0 (at the 1B release) · Firesale's public table for Coffers (before chunk 2) · whether chunk 3 happens (after chunk 2).

## 15. Ruled out, and why

- **Posting auctions from our side:** the game needs a click per post, and DaylightUI's Sell tab already does it.
- **Deleting items automatically:** the game allows one item per click, and it can't be undone.
- **The game's "sell all junk" call as a shortcut:** greys only, skips our protections, and no item-level history.
- **Casting Disenchant:** needs secure buttons; we only point it out (and name who can).
- **Bank and account bank actions in chunk 1:** not verified in Forever; low value.
- **Deciding anything at loot time:** the tooltip line already tells you.

## 16. Decisions, settled 2026-12-31

1. **Name, holder, logo:** EmberSoul Firesale · ExGadris · the EmberSoul flame (Identity, top).
2. **Coffers API:** built into Coffers; Firesale uses Coffers' prices by default and DaylightUI's when Coffers isn't installed.
3. **Who sells junk:** Firesale takes over, asked in the setup. Also for both addons: a What's new popup and the other-addons question (§11, §12).
4. **Who repairs:** Firesale by default, asked in the setup; the setup follows Scrap2's intro concept.
5. **Stop every 12 sales:** no, sell everything; "stop every 12" is an option.
6. **Characters:** rules and marks for all characters, with a per-category choice.
7. **Mark vs your Keep rules:** the mark wins (fixed protections still win over both).
8. **Always sell:** Coffers' advice by default; your own margin once you set one.
9. **No recent price:** keep until priced; greys and items that can't be auctioned vendor.
10. **Rare and better:** protected unless named.
11. **Scrap2 loaded:** not supported alongside Firesale (2027-01-01); it isn't on the known-addons list (§12).
12. **DaylightUI's bags module:** optional; without it no bag markers, and one line says so.
13. **DaylightUI's junk marks and locks:** read and respected, but Firesale naming the exact item overrides them.
14. **Coffers' Sell tab skip and "ready to post" row:** yes, chunk 2, a Coffers option that needs Firesale installed.
15. **Restock:** click to buy, chunk 2.
16. **Delete button in the bags-full note:** no, information only.
17. **Chat line at vendor close:** on, switchable.
18. **What's new:** our own popup in DaylightUI's look.
19. **Setup closed with X:** use the defaults.
20-25. **Settled 2027-01-01 with the build chunks:** the manual Sell junk buttons, HALO's junk and the protections, where who-sells and who-repairs live, which protections switch off, Scrap2 not supported, the marker corner (§14.6).

**Still open before building:** Glowey's addons, only if Glowey gives permission (§12) · banner art for What's new (from the EmberSoul logo; Nick's brand art, needed before 1B).
