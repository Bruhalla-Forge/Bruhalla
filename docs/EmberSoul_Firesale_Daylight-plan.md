# EmberSoul Firesale (DaylightUI plugin): draft plan

Owner: Nick (CurseForge **ExGadris**). Written 2026-12-31. **Draft for review: nothing is built.** Name chosen 2026-12-31: **EmberSoul Firesale**, "the plugin" or "Firesale" below.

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
2. **One notice line**, only when true: "Scrap2 sells junk: you chose Scrap2, so ours is paused" · "You gave junk selling back to DaylightUI" · "No recent prices: Always sell items wait for one".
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

1. **Never sold, whatever you set:** no vendor price · refundable · trade timer · quest item · equipment set (ours, and DaylightUI's set protection) · a bag you've set to skip junk selling.
2. **Firesale naming the exact item:** your marks, and items listed by name in a category. This beats your own broad Keep rules and DaylightUI's junk marks and locks (Nick: "a rule for an item in Firesale would override it"), with a warning chip in the preview when a rule or a DaylightUI lock disagrees.
3. **DaylightUI's Junk category** counts as Junk: the player's junk pins and whatever DaylightUI (or another plugin, such as HALO's junk filters) puts in that category, asked the way DaylightUI's own seller asks, per slot. Its **locks** count as kept. Read only, we never change them.
4. **Keep rules**, in your order.
5. **Sell rules**, in your order. "Greys → Junk" is the last one, there from the start, and can be switched off.
6. Nothing matched: **left alone**, and shown as such.

**When something isn't known yet** (item not loaded, Coffers not ready, price too old): a Keep rule counts it as a match, a Sell rule stops there and the item waits. A broad rule lower down can never sell what a rule above might have kept.

**Categories at the start:** Never sell, Always sell, Sell to vendor, Junk (greys). Only Junk is on and filled; the rest start empty. Your own categories: a name, a colour, an action, on/off.

**Protections that start on, as visible Keep rules** (switch any off): Rare and better, unless a rule or mark names the item · used in one of your known recipes (Coffers) · on your shopping list (Coffers) · appearance not collected yet (if the game answers it reliably in Forever, see tests).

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

What that gives the plugin, chunk by chunk:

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
| Selling | Who sells junk: this plugin / DaylightUI | this plugin |
| | Sell when the vendor opens | on |
| | Stop for a click: never / every 12 sales / before anything worth over X | never |
| | Pace: safe 0.25 s / normal 0.2 s / fast 0.15 s | normal |
| | Order: greys first then cheapest / cheapest first | greys first |
| | Chat line when the vendor closes | on |
| | Always show the strip | off |
| Protection | Equipment sets · uncollected appearances · used in my recipes · on my shopping list · refundable · DaylightUI locks, junk marks and skipped bags · Rare and better unless named | all on |
| Always sell | Compare with · margin · price too old after | Coffers' advice (DaylightUI's price without Coffers) · follow Coffers (20% without Coffers) · 7 days |
| Repair | Who repairs: this plugin / DaylightUI / nobody · below durability · guild funds first · spending cap | this plugin (asked in setup) · always · off · off |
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
3. **A list of known addons**, checked before the first vendor visit: each entry has its folder name, the job it does, a read-only check of whether that option is actually on in it, and where to turn it off. Installed is not the same as selling: we ask only when its option is on. Seed: Scrap (Scrap2), Daylight Autoloot, HALO (details below). Later candidates, each only after its files are reviewed: Leatrix Plus, ElvUI, Vendor, Dejunk, Peddler, "Forever Haggle".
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

**Decided 2026-12-31:** the Glowey-free list above. **Still to decide:** whether DaylightUI's own manual "Sell junk" buttons stay as they are (they sell by DaylightUI's logic, not ours) or are wrapped to use Firesale's rules.

## 13. What it hooks, and how safely

- **DaylightUI's documented plugin API:** registration, options pages, `StyleChanged`, bag paint, tooltip lines, data text, `Override` (to hold `Bags.sellJunk` and, when chosen, `NPC.autoRepair`), the vendor window frame, its public auction prices (the fallback when Coffers is missing).
- **DaylightUI internals, read only and guarded:** its junk marks and locks; the window adapter we reuse from Coffers.
- **The game:** selling, buy-back and repair at an open vendor; container and item facts. None of these return secret values; no combat data decides anything (selling only waits for combat to end).
- **Scrap2 and other sellers or repairers:** handled by the question in §12; we never touch their settings.
- **The Coffers fail-safe pattern:** every part can turn itself off and hand everything back, with one chat line. DaylightUI must keep working whatever the plugin does.

## 14. Build split

**Chunk 1: the whole selling product** (plugin) **+ Coffers API version 1** (a Coffers release, built alongside):
- the window (Overview, Rules, Sold) and options pages;
- the engine: protections, categories, rules, marks, Always sell;
- the seller and the strip, taking junk selling over from DaylightUI;
- repair;
- bag markers, tooltip lines, key bindings, data text, chat lines;
- Sold history with buy-back, itemised ledger entries in Coffers (when Coffers has the API);
- the setup guide, What's new, and the other-addons question (§11, §12), with the reviewed known-addons list.

**Coffers side** (Nick's Coffers chat): `EmberSoulCoffersAPI` v1 and the ledger call, plus its own setup guide, What's new and other-addons question to the same design. Firesale ships without waiting for it.

In-game tests inside this chunk, each with its fallback:

| Test | Fallback if it fails |
|---|---|
| 30+ items sell to the end from a timer, at 0.25 / 0.2 / 0.15 s, no blocked-action error | one click per batch on the strip |
| Closing the vendor mid-run uses or equips nothing | (must pass) |
| Taking junk selling from DaylightUI holds; giving it back makes us stand down | (must pass) |
| The strip under both vendor windows and through a swap | — |
| Refundable and trade-timer items are skipped | keep them by tooltip text |
| Buy back from our Sold tab | a hint to use the vendor's buy-back tab |
| "Appearance not collected" gives sane answers in Forever | the rule ships off, marked "not reliable in Forever yet" |
| "Levels below what I wear" | plain "item level below N" |
| The key over a hovered item, under DaylightUI's Rich and Simple tooltips | drag and right-click only |
| Shift-click into the add box (does chat also get the link?) | type the name |
| Guild-funds repair exists in Forever | the option hides |
| DaylightUI's plugin setup guide shows for Firesale in Forever, and X keeps the defaults | our own small window with the same pages |
| Autoloot's three sell switches read right through DaylightUI, including with its module off | treat Autoloot as selling whenever it is loaded |
| "Show me the setting" lands on Autoloot's and DaylightUI's toggles | open the plugin's section and name the setting |
| Asking DaylightUI's Junk category per slot includes HALO's junk filters | pins only, with a note that HALO's filters need DaylightUI's own seller |
| Taking repair from DaylightUI holds (`SettingInfo` has no holder for it) | say who repairs in our own options only |
| The safety net names the right addon for a sale we didn't start, with no taint | rely on the known-addons list only |
| What's new shows once per version and waits for other windows | show it on the next login instead |

**Chunk 2: the Coffers extras** in §9 (plus a small Coffers release for its new calls), restock by click.

**Chunk 3: only if you want it** after chunk 2: mail, bank, stack splitting, one-click delete.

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
11. **Scrap2 loaded:** no longer a silent pause; asked as part of §12.
12. **DaylightUI's bags module:** optional; without it no bag markers, and one line says so.
13. **DaylightUI's junk marks and locks:** read and respected, but Firesale naming the exact item overrides them.
14. **Coffers' Sell tab skip and "ready to post" row:** yes, chunk 2, a Coffers option that needs Firesale installed.
15. **Restock:** click to buy, chunk 2.
16. **Delete button in the bags-full note:** no, information only.
17. **Chat line at vendor close:** on, switchable.
18. **What's new:** our own popup in DaylightUI's look.
19. **Setup closed with X:** use the defaults.

**Still open before building:** DaylightUI's manual "Sell junk" buttons (§12) · Glowey's addons, only if Glowey gives permission (§12) · banner art for What's new (from the EmberSoul logo; Nick's brand art) · the build chunk list, once §12 is reviewed.
