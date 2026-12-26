# EmberSoul Coffers (DaylightUI Plugin): polish plan, 0.4.0

Owner: Nick (CurseForge **ExGadris**). Written 2026-12-25. Four rounds of pictures; the last one worked in the Ledger's answer in normal size, a time for the old-prices warning, auctions that end soon, switches for what shows, full pages on the first day, and all three coins on What to make. Status: **approved by Nick on 2026-12-25 ("Build it"). Built as 0.4.0 on 2026-12-26 (addon commit 5464c4d, mail fix 6f62a2b) and confirmed in game by Nick the same day.** What differs from the text is in §8.

Based on 0.3.1 (confirmed in game). Every screen was drawn from the real addon outside the game and reviewed for layout, ease of use, function and wording. The findings were then checked against the code. Pictures: `_ref/coffers-offline-runner/out/coffers-mockups-4.html`, and `coffers-mockups-3.html` for the pages that did not change (local only). The "Proposal" pictures are drawings.

**What Nick's notes changed:** the busy part is the rows of buttons, not the information. So choices become dropdowns, and the details stay on the page. The first round cut too many of them.

## 1. What is wrong today

The parts look like DaylightUI. The pages feel busy because **nothing is ranked**: every number, button and empty slot has the same weight, and the same fact shows two or three times. The review also found wrong numbers and wrong advice, listed in §4. Those matter more than the looks.

## 2. Rules for every page

1. The answer comes first, then the details. **Details are not cut to make a page calmer; buttons are.**
2. Only headlines and the graph's scale are rounded. Entries, prices, costs, profits, the shopping list's total, copied text and tooltips keep the detail they have today.
3. An empty page keeps its layout, so a new player sees what will be there (Nick). Its parts are grey, with one sentence and one next step on top. What has nothing to say right now shrinks to one small grey line, never a big empty box.
4. A fact shows once per page.
5. Green and red mean gained and lost, or ready and not ready. Blue marks where you are, what you picked, and words you can click. On our own pages dim grey text never does anything when clicked.
6. A choice of one out of several is a dropdown with a small arrow, time spans included. Buttons side by side are left only where they switch the page or the list beside them. A filter that is on shows its name with an x beside the menu, and how much it hides.
7. The x on a row always shows. Right-click still does the same.
8. In the Coffers window, a button that can't work right now isn't there, except on an empty page, where it is grey. In the auction window it stays in place, grey, with the reason.
9. One look for each thing: a group has blue capitals, a thin line and its total at the right; a recipe header has a faint band; a picked row has the blue wash; a grey box with a blue bar is a note.
10. One name for each thing: Lowest now, Usual price, Sold a day, Your cost, Net, All characters. The tooltip keeps its own words.
11. A price change and the margin are plain text; only a margin below zero is red.

## 3. Page by page

### Coffers window

- A **gear** beside the X opens the options page that fits the tab. The gold line is rounded; pointing at it shows each character's exact amount.
- The savings goal box has a dropdown for who saves. It and the note and copy boxes get a solid background, and the page behind them is darkened.
- Overview and Ledger share one range and one character, both dropdowns, in the same place on every page. The range gets "Last 90 days". The character menu is hidden while there is only one character. Saved between sessions: the range, the last Ledger view, day/week/month and the Prices range. The character, search and picked source last until you log out.

### Overview

- Gone: the title, the sentence, the one button per character (now one menu), and the gold on hand box, which repeats the header. With one character picked, their gold stands beside "Gold over time".
- Three boxes with large numbers: the picked range, today, on the market. "Last 30 days" is a choice in the range menu now. They line up with the columns below. The savings goal stands at the top left.
- **Best moves becomes "What to do now"**, in this order: undercut auctions, expired auctions to repost (new), auctions ending soon (new, Nick), auctions that ended (new), mail waiting with names, old prices (new), best craft, best deal.
  - A kind with something to do gets a full row. A kind with nothing right now shrinks to a small grey line at the end, two beside each other, so you always see what is watched (Nick): "No undercut auctions", "No expired auctions", "Nothing ending soon", "No auctions to collect", "No mail waiting", "Prices are recent", "Nothing worth crafting", "No deals". Recent activity moves with it and shows two to six rows.
  - **Ending soon:** "4 auctions end soon, you and Malefis, first in 40 min". It covers every character on this auction house; with one character the names are left out. The list is as old as that character's last visit to the auction house, so its tooltip says that some may have sold already. The link "My auctions" shows only at the auction house and when some of them are yours.
  - **Ended:** "5 auctions ended on Bankof, sold or expired, log on to collect". The game doesn't say which, only that their time is up. For the character you are on it says to look in your mailbox. With several: "9 auctions ended, you, Bankof and Malefis", and the tooltip has the number for each. Only a visit to that character's mailbox after the end clears it, not the auction house, because the gold and items are still in the mail. It counts saved auctions past their end, expired ones and sales not collected yet. After 30 days it is dropped, as the mail is gone by then.
  - **Old prices:** "Last full scan was 2 days ago", from DaylightUI's own Full scan button. A search for one item doesn't count. Without any full scan it says "Get prices".
  - **Undercut** is only known after your auctions were read at the auction house in this session. Until then its grey line has a dash and says "Undercut: checked at the auction house", never "No undercut auctions".
  - Away from the auction house, the best deal opens Prices, and expired auctions have no Repost link.
- **"Choose what shows" (new, Nick)**, a blue link in the heading, opens a small box like the savings goal's. Each of the eight kinds has a switch, and a kind that is off is gone completely, also from the side window's Today and the minimap tooltip.
  - Auctions ending soon: within 1 to 24 hours, 1 at first. Hours only, because auctions run 24 hours at most. With 2 or more, a 2-hour auction counts as ending soon as soon as it is posted.
  - Old prices: after 1 to 99 hours or days, 2 days at first.
  - Every switch and number counts at once; an empty box or 0 goes back to the last number. Escape or the x closes it. With everything off, the heading and the link stay.
  - It changes what is shown. The new kinds have no chat message or sound. Today's chat line for undercut auctions stays, with its own switch in the options.
  - Saved with the other Coffers options, so per DaylightUI profile.
- **New player (changed, Nick):** the whole page is there from the start. The graph has today's dot and one sentence. "Where it came from" and "Spent on" list their usual sources in grey with "none yet". "What to do now" starts with two steps, "Get prices" (press Full scan at the auction house) and "Learn your recipes" (open each profession once); each goes away once done. "Learn your recipes" shows only if the character has a crafting profession that wasn't read yet. They follow the switches for the best craft and for old prices. "Recent activity" shows a few grey example rows. The small grey lines under them name the rest, and craft and deal say what they still need. The Ledger, What to make and Shopping keep their layout the same way.

### Ledger

- One row on every view: the five views as text tabs, then the range and the character as dropdowns. Under it the answer, in the same size as the rest (Nick): "+329g in the last 14 days, earned 470g, spent 141g, 23g more than the 14 days before". That view's own controls stand under the range and the character.
- **List** stays the first view and **keeps its graph on top** (Nick). New: a click on a bar shows that day's entries and totals. The graph keeps all its bars and lights the picked one; another click, or the x on the day's name, shows everything again. When a bar covers more than a day, all of its days are picked. About 11 entries show instead of 9. The bottom line says that a right-click moves an entry or adds a note.
- "Earned and spent" is the same dropdown on List, Graph and Days, and one shared choice. "Filter" holds the smallest amount and grouping small loot. The smallest amount hides entries, so it shows as a name with an x, in a row above the list. Grouping hides nothing; the bottom line says it is on. "By source" or "By zone" is a dropdown above "Earned from". A picked source, zone or day shows as a name with an x. "Load older entries" moves to the bottom line, still by hand. A search with no hits offers "Search all time".
- **Graph:** two dropdowns of its own: earned and spent, only earned, only spent or gold over time; and by day, week or month.
- **Days:** two dropdowns: earned and spent, only earned or only spent; and by day, week or month. All columns stay, exact, "Its amount" included. Only Net has color.
- **Items:** it still starts with the items you added yourself (Nick). A dropdown adds "All items" (new): everything bought or sold in the range, highest net first, and a right-click puts an item on your own list.
- **Items and Characters:** controls that did nothing there are gone, and only Net has color, as on Days.
- "Balanced" shows only when something is off, as "5g 20s not accounted for".

### Prices

- Order: the suggestion, four numbers (lowest now, usual price, sold a day, range), what you own, then the charts.
- The best and worst weekday is a sentence above its chart, and their two bars show the percentage. "How many were listed" gets a heading like the other charts, and the dates show once.
- The time span is a dropdown. The change this week stands under the usual price; price swings move to its tooltip. What you paid on average and the legend of the graph stay.

### What to make

- One row of dropdowns: profession, character, filter. **A filter that hides recipes known to lose money starts on** (today all filters start off). It shows as "Losses hidden" with an x and says how many. Recipes without a price, and enchants that make no item, stay in the list at the end.
- **Gold, silver and copper in every money column** (Nick), in the list and on the right side. There is room for it at normal text size, also with a 108g flask; "Skill-up chance" in the list becomes "Skill-up". From the largest coin down every coin shows, zeros too (70s 00c), so the coins line up; today zeros are left out, so this is a new way of writing money with its own offline test. When large text or very large amounts leave no room for the names, copper goes first on that page, as today, and the tooltip has the exact amount.
- **All columns stay, Margin included** (Nick). "Per day" becomes "Sold a day". Who makes it, skill-up and cooldown stay under the name.
- **The right side keeps the full breakdown** (Nick): who can make it, each material with what you have and the price each, what is missing and its cost, then materials, sale, auction house cut, profit, margin and sold a day. New: a second column with the same for the number you want to make, and "You have 12, and 20 listed", so you don't craft more of what isn't selling. The list shows it too when you have any.
- After adding, "Added 10. Open the shopping list" shows and the number goes back to 1. "Add 5 more (10 listed)" stays.
- After sorting by a column, a blue "Best first" brings back the normal order.
- "Open the recipe" opens the profession for you if the game allows it from a click. If the test in game fails, it stays as it is today and only shows when it works.

### Shopping

- Have stays "54 / 100" and the recipe stays under each item. News joins it: "nobody is selling it", "3 in the mail". The bottom line keeps what today's line under the title says: items without a price, how far a search is, and what a click does.
- **Group by (new, Nick).** A dropdown, remembered:
  - **Where to buy it** (the start): auction house and vendor, each with its total.
  - **Recipe:** the recipe, its number, who makes it and what its materials still cost as a header, with its materials under it. Items added by hand come last. The Recipes column on the right goes away here, because the headers do its job: every recipe on the list has one, a click opens the same menu for the number, and it says "all materials here", "the rest is in the bank" or "on Bankof", "open its profession once" or "2 materials taken off, Put them back".
  - **No groups.**
  - When two recipes need the same material, what you own goes to the recipe you added first. The x on a material takes it off for every recipe, as today, and its tooltip says so.
  - The Next button, the side window and Copy as text use the same groups and order. An item two recipes need is bought once, in full.
- **Whose materials count (new, Nick 2026-12-25).** A "Count" menu beside the total: all characters (as today), only the one you're on, or one character by name. It covers that character's bags and bank, and is remembered for the whole account. It isn't shown when you have one character on this auction house.
  - The Next button, the total, Copy as text, the profession panel and "Your shopping list needs" on Buy all follow it.
  - What isn't counted is still named under the item ("20 on Bankof, not counted"), so nobody buys it twice by accident.
  - Bought items still in the mail count only for the character who bought them, unless all characters count. What you bought but isn't counted is named too ("46 bought by Exgadris, not counted"), and Next skips that item until you leave the auction house.
  - On What to make, "has 0 of 10" keeps looking at the character who makes the recipe. The line with what is missing follows this menu, so it matches the list.
- The green button names the item it opens ("Next: Arcane Crystal"), here and in the side window. "Search all" becomes "Update prices".
- **Prices say how sure they are (new):** a price not seen in the last hour reads "usual"; one that is 15 % or more above usual shows how much, in orange.
- A recipe that would lose money at these prices says so in red (new). Its tooltip has the full sum.
- Tooltips of materials name where they are: your bags, your bank, or which character.
- **An empty list keeps its columns, the Recipes side and the bottom buttons (grey)** (Nick). Over the list stand "Nothing on your list yet" and one button, "Pick a recipe in What to make". The same on the Shopping tab at the auction house.
- The add box suggests items while you type, as Prices already does. So does the one on Rules.
- "Copy as text" and "Clear list" go under More at the auction house. Away from it, the Next and Update prices buttons are left out.

### Auction house: the side window (new, Nick)

A Coffers window docked to the right of the auction window, on every tab. It takes the place of today's price panel, because DaylightUI allows one there. An x closes it; a small button left of the Coffers button opens it again. It remembers whether it was open. It remembers its view separately for Buy, Sell and My auctions: at first Shopping, Price and Today. On Rules it keeps the view it had. The button gets a tooltip that says what it opens.

- **Shopping:** what is left to buy, grouped as on the Shopping page. A click opens the item on Buy with the amount filled in. "Next" goes to the next item and names it. The game wants the purchase itself pressed on the Buy tab.
- **Price:** today's price panel for the item open on Buy, picked on Sell or clicked in the shopping list; otherwise the last item you looked at, and one sentence if there is none. It adds the change this week, what your list still needs, the cheapest weekday and "Add to shopping list".
- **Deals:** up to ten items under your Deal price that sell every day, each with when it was seen. The first is the same best deal as on Overview: what you save times how many sell. Weapons and armor are left out, because their versions share one price; the best deal on Overview leaves them out too. It fills after about three days of prices, and says so until then.
- **Watchlist:** DaylightUI's own favorites from Buy, with the price now, the usual price and the change this week.
- **Craft:** the best things to make, with profit, margin and sold a day. "+" puts the materials for one on the shopping list, and the row says how many are on it. A right-click has more.
- **Today:** what needs you (undercut, expired, ending soon, ended, an old full scan, mail waiting, what sold but hasn't reached your mailbox), then today's auction gold of all characters: collected, spent and deposits. Undercut, expired and sold are for the character you are on, because the game shows only those.

On the Shopping tab it shows Price instead of the same list twice. Opening an item on Buy no longer brings up its price graph by itself, unless the window is on Price. An option turns the whole window off.

### Auction house: the tabs

- **Buy:** no extra Next button; the side window has it.
- **Deals only**, the Deals view and the best deal use DaylightUI's own Deal price, so its green prices and our filter agree. Our slider goes.
- **Sell:** the rule is a real dropdown and also offers the ready-made rules, so picking one is enough. Under it, "Below your cost: 2g 58s" shows in orange when the price after the auction house's cut is less than the item cost you (new). The item list only warns ("Check price", "Holding").
- **My auctions:** a blue "Repost 3 expired" beside the search box, only while there are any.
- **Rules:**
  - **"Use it for" in the rule itself (new, Nick):** a dropdown with ticks for Everything else and the nine item types, Trade goods among them. "Everything else" is last. Today this works only from the list at the bottom left, where it is hard to find. A type has one rule, so an entry names the rule it has now. It is saved with the rule.
  - Price, If below that, If nobody else sells and How long become dropdowns, like Never below.
  - The sentence that explains the rule, Save, Undo and Delete stay.
  - Ready-made rules move into "New rule" once you have a rule, with their descriptions. "Which rule applies" lists the types with their own rule and Everything else.
- **Expired:** click a row to choose what to repost. Still one item for each press. Shorter status words, ready items first.

### Profession window, tooltip, options

- **Profession panel:** everything it lists today stays. Each recipe also shows who makes it, and the real name instead of "Recipe 18405".
- **Tooltip: every line stays as it is today** (Nick), all on. One line is added, see §4 no. 2.
- **At a vendor (new):** one chat line when the vendor sells something still on your shopping list, once per visit, with a switch in the options.
- **Minimap and info bar tooltips (new):** under today's gold, up to seven lines: undercut, expired, ending soon, ended, mail waiting, an old full scan, still to buy. They follow the switches in "Choose what shows", except "still to buy", which shows while the list has something on it.
- **Options:** the auction house a character uses becomes a dropdown. "Delete data" instead of a second meaning of Reset. The Fold the panel switch goes, because the panel has its own button.

## 4. Things that are wrong today and get fixed

1. **Mail between your own characters** counts as earned and as spent. It gets its own source and stays out of the account totals. Old days can't be corrected.
2. **"Keep for crafting"** shows for anything a recipe uses, whatever it is worth. The line stays, and a second one under it says what to do if you sell it anyway: "If you sell it: Sell to a vendor".
3. **Taking a material off** a recipe can make Shopping say you have everything. It will say "2 materials taken off" with "Put them back".
4. **"All materials here"** shows even when they are in the bank or on another character. Green will mean the character who makes it carries everything.
5. **Profit** on What to make is always yellow instead of green or red.
6. **Gold that changed while Coffers was off** counts in the daily average and the savings goal's date. It is left out of both. Today still includes it and says so.
7. **A deleted character's gold** counts forever. Right-click on the Characters view gets "Forget this character...", which asks first.
8. **The text beside Repost** is tied to the middle of the page, so messages can show far from the button.
9. **Copy as text** doesn't paste into columns in a spreadsheet. It will use tabs and plain numbers.
10. **Recipe names** can show as "Recipe 18405". The saved name is used instead.

## 5. Settled unless Nick says otherwise

- **Auctions you cancel after being undercut** also show on the Expired page, as "Cancelled, in your mail". Other cancelled auctions don't.
- **Tab names and their order stay** as they are.
- **Everything Nick asked for earlier stays.** What moves is one click or one hover away; nothing on that list is removed.

**What takes one more click than today**, because it moves into a dropdown: a time span, one character, by day, week or month, the graph's two kinds, by source or zone, only earned or only spent, smallest amount, grouping loot, the filters on What to make, and four rows of a rule. Also Copy and Clear at the auction house, and the price graph when the side window shows something else.

**Not in this build:**

- Rules for part of a type, such as only cloth. The game may offer it, but that needs a test in game first.
- A list of everything rising in price. The Watchlist shows it for your favorites; the whole market would need a new, heavier look through all prices.
- "Flips": Deals is our answer to it.

**Buttons that stay buttons, on purpose:** the window tabs, the five Ledger views, the side window's six views, Rules and Expired, and Recent, Owned and Shopping on Prices. They switch what you see and you flip between them all the time. DaylightUI's own buttons on Buy, Sell and My auctions stay as DaylightUI draws them.

## 6. How it gets built

**One build, 0.4.0.** The pages share the same controls and totals, so splitting them would mean testing the same screens twice.

1. The wrong numbers and advice (§4), with offline tests for each.
2. Shared pieces: rounded money, menu button, row x, item suggestions, darkened boxes, shared range.
3. Coffers window, then the auction house with the side window, profession panel, tooltip and options.
4. The full offline test suite, and pictures of every page at 80, 100 and 130 % text size.
5. README, CurseForge text and changelog; a copy in `builds/`; one in-game checklist by area.

**Saved data:** the ledger keeps its form. New settings get defaults. Items bought and still in the mail also note who bought them; older notes count for everyone. The old Deals number stays as a fallback.

## 7. Risks

- **Room on the screen:** the auction window with the side window is 1,266 wide instead of 960. Where that doesn't fit, the auction window moves left while the side window is open, and back afterwards. If the screen is too narrow even then, it stays closed and its button says why. To be tested in game.
- **"Next" skips** an item that is still open on Buy. That is on purpose today, but easier to do by accident beside the Buy page, so the button names the item it goes to.
- **Grouping by recipe** needs new counting per recipe, with its own offline tests, so the groups always add up to the total. The picked day on the List's graph is new work too, and so is "All items", whose total has to match the ledger for the same days.
- **Ticks in a dropdown and the arrow button** come from DaylightUI but aren't in its plugin guide. If a later version drops them, the item types go back to the list on the left.
- **The Count menu and the mail:** the list notices bought items by watching how many you own. That check keeps counting every character, whatever the menu says, or a change of menu at the mailbox would look like a delivery. It gets its own offline tests.
- **Counting one character while playing another:** what you buy lands in your own bags, so the list asks for it again until you mail it over. The line under the item says where it is.
- **A picked character that is forgotten or on another auction house:** the menu falls back to all characters.
- **Pieces on DaylightUI's own pages** (Expired button on My auctions, the side window's button, the favorites, the gear) use its internals. Each checks that the piece exists and stays away if not. The old ways in remain.
- **Opening a profession from our button** needs a real click and a test in game.
- **130 % text size** is tightest on the Ledger's two top rows and the side window's six buttons. There the search box gets narrower and the comparison with the days before gets shorter or moves to a tooltip.
- **Rows that come and go** can make the Overview jump. It is laid out again only when the set of rows changes. While the page is open it looks at the clock once a minute, because auctions end without the game telling us.
- **Mailbox visits:** the time of the last visit is saved when the mailbox opens and closes, so an empty one counts too. Checked in game.
- **The time of the last Full scan** is inside DaylightUI and not in its plugin guide. If it is missing, the old-prices row stays away.
- **The Overview's right side at 130 %:** the small lines go one below the other where two don't fit, Recent activity drops to two rows, and after that the side scrolls as it does today.
- **Three coins at 130 % text size** don't fit beside long recipe names, so there the copper is left out as described.
- **Blizzard's UI source:** the local copy is 1.60.1 (71346) and the game is at 71619. Anything new we call is checked against the newer one first.

## 8. As built: what differs from the text above

- With a source or zone picked, the bars on the Ledger's List show only that one, as in 0.3.1. The picture still showed all of them.
- Gold per hour also leaves out mail between your own characters.
- Such mail is recognized by first name and surname, which Coffers saves at each login. Until a character has logged in once with 0.4.0, its first name alone counts.
- "Undercut" says "none in 20 of 25 checked" until every auction was compared. Opening My auctions checks the rest.
- The side window's Today says "Sold, gold not collected yet", because the letter arrives after an hour but the gold still waits in it.
- "Open the recipe" is a blue link beside "Who can make it".
