# EmberSoul Coffers: the Coffers mailbox (0.3.0)

Owner: Nick (CurseForge **ExGadris**). Written 2026-12-14. Status: **design for sign-off. Nothing is built.**

Nick's pick: **"Full Coffers mailbox"**. The game's mailbox is reskinned in full, the way the Auction House is. The game's `MailFrame` is parked, and Coffers shows its own **Inbox** and **Send** pages in the main window. The helper panel that sits beside `MailFrame` today is retired. This replaces the plan's v1 line "Sending mail. Deleting mail." (out of scope), which is now in scope at Nick's request.

**Source keys.** All Blizzard paths are under `_ref/wow-ui-source/Interface/AddOns/` (Forever 1.60.1, build 71346, the `_ref` checkout dated 2026-12-09).
- **MF** = `Blizzard_MailFrame/MailFrame.lua`
- **MX** = `Blizzard_MailFrame/MailFrame.xml`
- **MID** = `Blizzard_APIDocumentationGenerated/MailInfoDocumentation.lua`
- **STD** = `Blizzard_APIDocumentationGenerated/SecureTransferDocumentation.lua`
- **STU** = `Blizzard_SecureTransferUI/Blizzard_SecureTransferUI.lua`
- **ACD** = `Blizzard_APIDocumentationGenerated/AutoCompleteDocumentation.lua`
- **AC** = `Blizzard_AutoComplete/AutoComplete.lua`
- **CD** = `Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua`
- **GCD** = `Blizzard_APIDocumentationGenerated/GameCursorDocumentation.lua`
- **TID** = `Blizzard_APIDocumentationGenerated/TooltipInfoDocumentation.lua`
- **GDD** = `Blizzard_StaticPopup_Game/GameDialogDefs.lua`
- **PIM** = `Blizzard_UIPanels_Game/Shared/PlayerInteractionFrameManager.lua`
- **UPM** = `Blizzard_UIParentPanelManager/Shared/UIParentPanelManager.lua`
- **UPW** = `Blizzard_UIParentPanelManager/Mainline/UIPanelWindows.lua`

Our files are under `EmberSoul_Coffers/`.

**There is no Camelot override for the mailbox.** `Blizzard_MailFrame` has only `MailFrame.lua`, `MailFrame.xml` and `Localization.lua`. Its toc reads `AllowLoadGameType: mainline` with no `LoadOnDemand`, so `MailFrame` exists from login. The only Camelot mail file is the minimap's `Blizzard_Minimap/Camelot/MinimapMailFrameTemplate.xml`, which is not ours to touch.

**Status codes** (as in the main plan):
- **V**: in the generated docs for this build.
- **V-src**: exists because Forever's own UI calls it.
- **U**: UNVERIFIED.
- **R**: `HasRestrictions` in the docs, so secure code only: we never call it.

---

## 1. Concept

- **Visiting a mailbox** with the owner set to Coffers:
  - The game still opens its `MailFrame` (PIM:114-137 → `MailFrame_Show`, MF:99-116). We park it: it stays shown, but it is see-through, takes no mouse and is shrunk to a dot.
  - Our main window opens on **Mailbox > Inbox**, at strata HIGH like the AH.
  - Closing our window (its X, Escape or the toggle key) calls `CloseMail()`.
- **Inbox page:**
  - A header with the gold waiting, letter and item counts, a progress bar, **Collect next** and **Gold next**, and the swap icon.
  - Kind chips: All, AH sales, Bought, Expired, From players, Other, COD and GM.
  - The letter list on the left and the open letter on the right:
    - text and AH invoice breakdown;
    - attachments with item tooltips;
    - Take gold, take one item, Take all, Reply, Return or Delete.
- **Send page:**
  - To, with suggestions from the game's autocomplete and your alts.
  - Subject, Message, and Send gold *or* COD.
  - 12 attachment slots, filled from a bag picker or by dropping the cursor item.
  - Postage, Send, and a clear form after success.
- **One game action per press.** Every take, return, delete or send happens synchronously inside our own button click or key press. Nothing loops, and nothing runs from a timer or an event (plan decision 8, kept).
- **The game's mailbox keeps working whatever we do.** Every park records an undo. In combat at `MAIL_SHOW` the game's window is left alone. If anything errors, the fail-safe hands `MailFrame` back at full size.
- **Owner setting `settings.owners.mail`:**
  - Values are `"coffers" | "blizzard"`, plus `"daylight"` if D1 is accepted. The default is `"coffers"`.
  - A Settings card sits beside the AH and profession owner cards.
  - The swap icon on our Mail pages asks first.
  - A small Coffers button on the game's `MailFrame` switches back.

## 2. What the game's mailbox does (facts we design around)

| Fact | Source | Consequence for us |
|---|---|---|
| `MailMixin:OnHide` calls `CloseMail()`, hides `OpenMailFrame` and clears the send boxes. | MF:49-57 | **Never hide `MailFrame` while the visit is ours.** Park it instead (alpha 0, no mouse, scale 0.01), as `AH/Takeover.lua` does with `AuctionHouseFrame`. |
| The mailbox is a player interaction. `MailFrame_Show` calls `ShowUIPanel`, closes the mail if the panel did not show, opens all bags, sets tab 1 (Inbox) and refreshes the inbox. `MailFrame_Hide` calls `HideUIPanel`. | MF:99-135, PIM:114-163 | `MAIL_SHOW` and the frame's `OnShow` may come in either order. Hook `OnShow` and check again a frame later (the AH pattern, `AH/Takeover.lua:369-394`). |
| `UIPanelWindows["MailFrame"] = { area = "left", pushable = 0 }`. | UPW:21 | Parked, it still holds the left slot, so another left panel closes the mail as it does in the game. Re-run `UpdateUIPanelPositions` after parking so the panels beside it don't leave a 384-pixel gap (`AH/Takeover.lua:124-132`). |
| `MailFrame` is a plain `ButtonFrameTemplate` frame: no `protected` attribute. | MX:277 | Parking is not blocked in combat, but we keep the house rule anyway: park and unpark only out of combat. |
| `OpenMailFrame` is a separate top-level frame anchored to `MailFrame`'s TOPRIGHT, listed in `UIChildWindows`. | MX:900-903, UPM:11-13 | If a letter is open in the game's window when we take a visit over mid-way, park `OpenMailFrame` too (its own undo). Hiding it would run `OpenMailMixin:OnHide` (MF:564-590), which may call `DeleteInboxItem` under our taint. |
| On `MAIL_INBOX_UPDATE` the frame runs `InboxFrame:Update()` even while parked. When only part of the inbox is shown it calls `RefreshInbox` → `CheckInbox`, throttled by `C_Mail.CanCheckInbox`. | MF:138-141, 316-321, 237-253 | With more than 50 letters, more arrive by themselves during the visit: we don't call `CheckInbox` (T50). The old helper's line "More letters will show once you close and open the mailbox" becomes "More letters are loading". |
| `MAIL_SEND_SUCCESS` runs `SendMailFrame_Reset`, which calls `SendMailNameEditBox:SetFocus()`. | MF:144-150, 1424-1433 | The parked edit box may grab the keyboard after our send (T46). Mitigation: on `MAIL_SEND_SUCCESS`, if `GetCurrentKeyBoardFocus()` is that box, call its `:ClearFocus()` (a method call, not an assignment) and focus our To box. |
| Tab switching calls `SetSendMailShowing(true/false)`. The engine uses this flag so that right-clicking a bag item attaches it. | MF:208, 216, 56 | The parked frame stays on the Inbox tab, so the flag is false. Our Send page sets it true on show and false on hide (T45). Fallback: picker and drop only. |
| Delete or return: if `InboxItemCanDelete(i)` the button deletes, with a confirm when items or gold remain (`DELETE_MAIL` / `DELETE_MONEY`); otherwise it returns to sender (`ReturnInboxItem`). | MF:1049-1053, 1113-1130, GDD:993-1023 | One button per letter, "Delete" or "Return", by the game's rule. We confirm with our own popover (D3). Blizzard's popups use `InboxFrame.openMailID`, so we never show them. |
| COD: taking an attachment from a COD letter asks for confirmation (`COD_CONFIRMATION`), or `COD_ALERT` when you can't afford it. Shift-click auto-loot on a COD letter goes through `COD_CONFIRMATION_AUTO_LOOT` → `AutoLootMailItem`. | MF:1167-1179, 475-481, GDD:956-991 | Our letter view shows "Pay X to take" behind our own confirm popover. The `TakeInboxItem` / `AutoLootMailItem` call runs inside the confirm's click. |
| Open All skips GM and COD letters, stops when bags are full, and paces `TakeInboxMoney` / `TakeInboxItem` from `OnUpdate`, waiting on `C_Mail.IsCommandPending`. | MF:1554-1568, 1634-1658, 1680-1694 | The client lets Blizzard's own secure code take mail without a hardware event. For addon code that is **U**, so the one-per-press rule stays. Collect next keeps skipping GM and COD letters. |
| Taking a stranger's gold, or sending gold or items to a stranger, raises `SECURE_TRANSFER_CONFIRM_TAKE_MAIL_MONEY` / `_SEND_MAIL`. The secure dialog calls `C_SecureTransfer.TakeMailMoney/SendMail` (both **R**, STD:91, 116), centred on screen at strata DIALOG. | STU:132-158, 301-313, 343-365 | That dialog sits above our HIGH window. We show "Confirm in the game's dialog", move our ledger Expect to 120 s, and on `SECURE_TRANSFER_CANCEL` we free the buttons. The take side already works this way today (`Gold/Mail.lua:952-979`, T37). |
| Refundable items lock with `MAIL_LOCK_SEND_ITEMS` → the game's `CONFIRM_MAIL_ITEM_UNREFUNDABLE` popup → `RespondMailLockSendItem`. | MF:163-171, GDD:2802-2814 | The game's popup handles it. Our Send page shows "Confirm in the game's dialog" until `MAIL_UNLOCK_SEND_ITEMS`. |
| Limits: 12 send slots, 16 receive slots, COD at most 10,000 g, To 77 letters, Subject 64, Message 500. A subject is required; it fills itself from the first attachment. COD needs an item and `C_Mail.IsCODEnabled()`. | MF:3-10, MX:563/593/681, MF:1322-1344, 1435-1467 | Copied as numbers (behaviour, not code). Read the globals when they exist (`ATTACHMENTS_MAX_SEND`, `ATTACHMENTS_MAX_RECEIVE`, `MAX_COD_AMOUNT`), with these as fallbacks. |
| The name box autocompletes with `C_AutoComplete.GetAutoCompleteResults` and `AUTOCOMPLETE_LIST.MAIL` (all characters, no Battle.net). | MX:630, AC:19-22, 106 | We call the same API for our suggestions. |

**DaylightUI** (read only to learn what to avoid):
- DaylightUI's core addon has a "Mailbox" module that also holds `MailFrame` aside and shows its own window. Its `enabled` setting picks it.
- It steps aside for Postal and Postalmax (`Custom Map Skin/DaylightUI/Mail/Module.lua`).
- Its notes say TradeSkillMaster hooks `MailFrame`'s `OnHide` (`Custom Map Skin/DaylightUI/Mail/Window.lua:6-9`).
- **Two addons must never park the same frame**, so we need the step-aside rules in §3.3. No DaylightUI code is copied.

## 3. Hooks, parking and unparking (Mail/Takeover.lua)

The shape follows `AH/Takeover.lua`. Nothing is hooked by replacing a Blizzard function.

### 3.1 State (this visit)
```
state = { open, decided, ours, parked, undo, savedScale,
          letterParked, letterUndo, letterScale,       -- OpenMailFrame
          hooked, swapBack, sendShowing, thisVisitGame }
```

### 3.2 Hooks
- `ns.HookScript(MailFrame, "OnShow", onHostShow)`: `decide()`, then `park()` if ours, else `updateSwapBack()`.
- `ns.HookScript(MailFrame, "OnHide", onHostHide)`: unpark if the visit is closed, hide the swap-back button.
- `ns.HookScript(OpenMailFrame, "OnShow", …)`: re-apply the parked look while the visit is ours.
- Events through `ns.On`: `MAIL_SHOW` (open, decide, park now and again a frame later, open our window on `inbox`) and `MAIL_CLOSED` (close our Mail view, unpark).
- `Gold/Mail.lua` keeps its own `MAIL_SHOW` / `MAIL_CLOSED` handlers for the data. Both listen; there is no ordering dependency.
- `MailFrame` loads at login (toc has no LoadOnDemand), so the hooks are installed on `PlayerReady`, guarded by `type(_G.MailFrame) == "table"`.

### 3.3 Decide (once per visit, at most one chat line)
1. Still parked from a visit that closed in combat → ours.
2. `Owner()` is not `"coffers"` → not ours.
3. `InCombatLockdown()` → not ours: "you are in combat, so the game's mailbox opens this time."
4. Otherwise ours.

`Owner()`:
- `"blizzard"` until Welcome is finished.
- `"blizzard"` for this visit when the player picked **Game window (this visit)** (D11).
- When DaylightUI's mailbox is on, `DaylightUI.API.GetSetting("Mailbox", "enabled") == true` (local `Custom Map Skin/DaylightUI/API.md:601-608`; **U**, T49): `"daylight"` if D1 is accepted, otherwise we simply don't park. One line per session.
- When Postal, Postalmax or TradeSkillMaster is loaded (D2): `"blizzard"`, with one line per session.
- Otherwise the saved value.
- Before parking, a `parkedByOther(f)` check (alpha < 0.05 or scale < 0.1 while we haven't parked; the `Craft/Takeover.lua` idiom) makes us step aside for any other addon that holds the frame.

### 3.4 Park, unpark, relayout
- **`park()`**, out of combat only:
  - Saves the scale, then sets alpha 0, `EnableMouse(false)` and scale 0.01.
  - `state.undo = ns.AddUndo("unpark MailFrame", restoreFrame, true)`.
  - Calls `relayout()` next frame: `UpdateUIPanelPositions(MailFrame)` (UPM:1192), only while `GetUIPanel("left") == MailFrame`.
  - If `OpenMailFrame` is shown, it gets the same treatment with its own undo.
- **`unpark()`**: `ns.AfterCombat(…, "mail park")`. It removes the undos, restores the frames and relays out.
- **`restoreFrame()`** is plain code, so the fail-safe can run it after we are off.
- **Re-park after every Show:** the panel manager can re-show the frame.

### 3.5 Closing
- **Our window hides** (`WindowHidden`) while the visit is ours → `CloseMail()`. This is V-src (MF:50, 102), used the way `AH/Takeover.lua:440-444` uses `C_AuctionHouse.CloseAuctionHouse`.
- `MAIL_CLOSED` then reaches the interaction manager, which runs `MailFrame_Hide` → `HideUIPanel`. Our `OnHide` hook unparks with no flash.
- Fallbacks (T40):
  1. `C_PlayerInteractionManager.ClearInteraction(Enum.PlayerInteractionType.MailInfo)`. It is V (`PlayerInteractionManagerDocumentation.lua:11`, not R; MailInfo = 17 in `PlayerInteractionManagerConstantsDocumentation.lua:30`).
  2. Out of combat, `HideUIPanel(MailFrame)`, whose `OnHide` calls `CloseMail` itself.
- **Escape** with both frames shown: `CloseAllWindows` (UPM:1175-1190) hides `MailFrame`, which closes the mail, and our window is in `UISpecialFrames`. The mail closes once (T53).
- **Switching pages** in our window (say to Ledger) keeps the mailbox open, as with the AH. The status bar keeps the "Mailbox · N letters" segment (`Gold/Mail.lua:774-782`).
- **`MAIL_CLOSED`**:
  - If our current page is `inbox` or `send`, hide the window. Otherwise leave it open.
  - Strata goes back to MEDIUM unless the AH or a profession visit still holds it. This mirrors `Craft/Takeover.lua closeOurViews`, which checks `ns.AH.IsOpen()`.
  - `SetSendMailShowing(false)` if we set it.

### 3.6 Owner changes mid-visit (`SettingsChanged` "owners.mail")
- **To Coffers** (Settings, or the Coffers button on the game's window):
  - In combat: "the change applies once this fight ends", then re-run after the fight.
  - Otherwise: `ours = true`, `park()` (`OpenMailFrame` too) and open our window on `inbox`.
- **To the game** (swap icon after its confirm, or Settings):
  - Set `ours = false` first, so hiding our Mail view keeps the mailbox open.
  - Then `unpark()`. The game's window comes back on its Inbox tab.
  - Then close our Mail view and run `updateSwapBack()`.

### 3.7 Swap-back button on the game's MailFrame
This copies the shape of our own `Craft/Takeover.lua:767-823`.
- `UI.IconButton(MailFrame, Theme.EMBLEM_PNG, "Use the EmberSoul Coffers mailbox", …)` with the description "Coffers' mailbox opens from now on. Switch back with its swap icon, or in Settings."
- Anchored left of `MailFrame.CloseButton` (`ButtonFrameTemplate`; MF:71-76 uses `self.CloseButton`). The fallback is TOPRIGHT −30, −1.
- Shown only while the game runs the visit, Welcome is done and we haven't parked. Shown and hidden out of combat (`ns.AfterCombat` key "mail swapback").
- It has an undo, so it hides when the fail-safe trips.
- Click → `Mail.Takeover.UseCoffersWindow()`: `owners.mailChosen = true`, then `owners.mail = "coffers"`.

### 3.8 The swap icon on our Mail pages
- Each Mail page's top row has a glyph-`"swap"` `UI.IconButton` with a tooltip. It asks first through `UI.OpenPopover`, exactly like `Craft/ProfessionWindow.lua:336-352`:
  - **Use the game's mailbox** ("From now on. Switch back with the Coffers button on its title bar, or in Settings."): sets `mailChosen` and `owners.mail = "blizzard"`.
  - **Game window, this visit only** (D11): unparks for this visit and changes no setting. Useful for what our pages leave out: report spam, take a copy of a letter, crafting-order mail.
  - **Keep this window.**

## 4. Settings and saved data (Data.lua, Setup/Settings.lua)

- **`Data.lua` DEFAULTS:**
  - `owners = { ah = "coffers", prof = "coffers", mail = "coffers" }`.
  - `owners.mailChosen` is *not* in DEFAULTS. It is written `true` on a real pick: the Settings card, the swap popover's first option, or the Coffers button. The same idiom as `ahChosen` / `profChosen` (`Data.lua:80-82`).
  - Existing players get Coffers' mailbox on update. That is the chosen default; the CurseForge changelog says so.
- **`settings.mail.panel` is retired** (D9):
  - It meant "show the side helper", which no longer exists, so its value has no successor.
  - A one-time tidy in `Data.lua` (beside `fixOwners`, `Data.lua:179-192`) deletes `settings.mail.panel`, and `settings.mail` once it is empty.
  - DEFAULTS drops `mail = { panel = true }`. No schema bump: nothing reads the key, and the change is additive otherwise.
- **Settings card "Mailbox window"** (`Setup/Settings.lua`, `buildMailOwnerCard`), placed after the profession card in the left column:
  - A `UI.OptionGroup`: **EmberSoul Coffers** ("Replaces the game's mailbox: inbox, letters and sending."), DaylightUI (D1, disabled unless its mailbox is on) and **The game's own mailbox** ("Blizzard's window. Coffers still books your mail gold and keeps the Collect next keys.").
  - A dim line under it: "Auction house cut: 5% (estimated)". This moves from the old Mailbox card.
  - A dim note when D2 applies: "Postal is loaded, so the game's mailbox opens."
  - `Mail.BuildSettingsCard` (the old Mailbox card) is removed, and so is its `externalCard(ns.Mail, …)` line (`Setup/Settings.lua:204, 217`).
  - Value sync goes beside `Setup/Settings.lua:410-415`.
- **Welcome stays unchanged** (D8): the default `"coffers"` applies, with no new step.
- **Saved-data size.** This relates to the "filling up quickly" worry: the mailbox saves almost nothing new.
  - No inbox snapshot is saved. Letters are read live while the box is open.
  - Saved per character: the existing `chars[k].mailWaiting = { copper, count, at }` (three numbers). Per account: `owners.mail` and `owners.mailChosen`.
  - Removing `mail.panel` shrinks the file slightly.
  - Recent recipients are not saved (D5).

## 5. Pages and layout

**Window integration** (`UI/Window.lua` is unchanged):
- `Window.RegisterNavGroup("mail", { title = "Mailbox", order = 25 })` in `Mail/Takeover.lua`. Order 25 puts it after the Auction House (20) and before Crafting (30) (D7).
- `Window.RegisterPage("inbox", { title = "Inbox", navGroup = "mail", order = 10, … })` in `Mail/Inbox.lua`.
- `Window.RegisterPage("send", { title = "Send", navGroup = "mail", order = 20, … })` in `Mail/Send.lua`.
- Group note: "Open · at the mailbox" (good) while open, "Visit a mailbox" (neutral) otherwise, like `AH/Takeover.lua:297-305`.

**Size budget.** At the minimum window (940 × 600, `UI/Window.lua:32-34`, nav 180, pads 18/14) the content area is about **724 × 470**. Everything must fit there at font size 18 (`Look/Appearance.lua:51`). Each text row measures itself (`esMeasure` / `GetUnboundedStringWidth`), as `Gold/Mail.lua:622-666` does today.

### 5.1 Inbox (Mail/Inbox.lua)

```
┌ Mailbox   [ Inbox | Send ]                                Open · at the mailbox ┐
│ 1,234g waiting · 23 letters · 41 items                                    [⇄]  │  header row 1
│ [■■■■■■■■■□□□□□□ 9 of 31 taken      ]          [ Collect next ] [ Gold next ]  │  header row 2
│ (All 23) (AH sales 9) (Bought 3) (Expired 4) (Players 2) (Other 3) (COD/GM 2)  │  chips (wrap)
├────────────────────────────────────┬───────────────────────────────────────────┤
│ ▣ Auction House     [AH sale]  12g │ From  Auction House            [AH sale] │
│   Sold: Linen Cloth          29 d  │ Auction successful: Linen Cloth           │
│ ▣ Thrall            [Player]  COD! │ Returned in 29 days                       │
│   Ore for you                 3 d  │ ─────────────────────────────────────────│
│ ▣ Auction House     [Expired] ▢▢+2 │ Sale price 12g 50s · Deposit 40s          │
│   Expired: Copper Bar        2 h   │ AH cut −63s · You receive 12g 27s         │
│ …                                  │ (or the letter text, scrolling)           │
│                                    │ Attachments  ▢x20 ▢x5 ▢ ▢                │
│                                    │ Gold 12g 27s                 [Take gold]  │
│                                    │ [ Take all ] [ Reply ] [ Delete ]         │
└────────────────────────────────────┴───────────────────────────────────────────┘
```

**Header.**
- Row 1 holds the summary (`UI.Money` + counts) and the swap icon.
- Row 2 holds a `UI.ProgressBar` ("N of M taken", the logic in `Gold/Mail.lua:807-816`) and **Collect next** / **Gold next**. These keep the existing tooltips and the key-binding note, and call `Mail.CollectNextClick()` / `GoldNextClick()`.
- The status line under the buttons (`Mail.NextState().nextText` plus notes) sits under row 2 and wraps.
- When the two rows can't share a line at font 18, the buttons wrap under the bar.

**Chips** (`UI.Chip`, radio).
- Groups and their order come from `Gold/Mail.lua` GROUPS (`:55-62`): `sale`, `bought`, `expired`, `player`, `other`, `skipped` (COD and GM), plus All.
- Each chip shows its count. Chips with 0 letters are hidden, except All.

**List** (`UI.ScrollList`, selectable, `keyOf = sig`):
- Rows are two lines (rowHeight from the font).
- Line 1: item icon (`firstItemLink` texture, or the stationery or package icon from `GetInboxHeaderInfo`), sender, a kind pill, and gold on the right in text colour. COD shows as "COD 5g" in warn, GM as a "GM" pill.
- Line 2: subject (truncated, with the full text in a tooltip) and expiry on the right. Expiry is "29 d" when more than a day is left (from `daysLeft`), or hours and minutes in the danger colour, as MF:391-395 does. The tooltip says "Deleted in" or "Returned in" from `InboxItemCanDelete` (MF:399-403).
- Unread letters use the text colour. Read ones are dimmed (from `wasRead`).
- Up to 3 mini attachment icons with "+N" appear left of the gold when the list is at least 420 wide; narrower, they become "x items".
- Hovering a row shows the game's tooltip (`GameTooltip:SetInboxItem(i)` when there is one item; the `TID:356` handler) or our summary.
- Selection is kept across inbox updates by signature. When the open letter disappears (emptied AH letters vanish), the next letter at the same position opens. That makes the flow **Take all, next letter, Take all**.

**Letter view** (opened by clicking a row):
- Calls `GetInboxText(i)` once: body text, `isTakeable`, `isInvoice` (MF:781). This marks the letter read (T28, already known). The list never calls it.
- **Invoice block** from `GetInboxInvoiceInfo` (MF:790-866):
  - Buyer: item bought and price paid.
  - Seller: sale price (per item when `count > 1`), deposit, AH cut, and you receive = bid + deposit − consignment (MF:836).
  - `seller_temp_invoice`: "Gold arrives at HH:MM" (MF:847-866).
  - Otherwise the body text, in a scrolling text area.
- **Attachments:**
  - Up to 16 slots (`ATTACHMENTS_MAX_RECEIVE`, MF:7) at 36 px, each a `UI.ItemIcon` with a count.
  - Data comes from `GetInboxItem(i, j)` → name, itemID, texture, count, quality, canUse, isCurrency (MF:712). Items you can't use are tinted (MF:725-729).
  - Tooltip: `GameTooltip:SetInboxItem(i, j)` (MF:1158). On COD letters it adds a "COD 5g" money line, red when you can't afford it (MF:1160-1163).
  - Click → take this one (`TakeInboxItem`).
- **Gold** row: "Take gold" → `TakeInboxMoney`.
- **Buttons:**
  - **Take all** → `AutoLootMailItem(i)`: one call takes the letter's gold and every item (MF:478).
  - **Reply**: disabled when `not canReply`, there is no sender, or it is yourself (MF:768-772). It sends To = sender and Subject = `MAIL_REPLY_PREFIX .. " " .. subject` (MF:1095; global string **U**, fallback "Re:") to the Send page, with the reply index.
  - **Delete** or **Return**, by `InboxItemCanDelete(i)` (MF:1049-1053), both behind a confirm popover (D3).
  - A row of three buttons that doesn't fit wraps to two rows.
- **COD letters:**
  - Attachments say "Pay 5g to take". A click opens a confirm popover: "Pay 5g 20s and take Linen Cloth ×20?" with **Pay and take** / **Cancel**. The `TakeInboxItem` runs in that pick.
  - When `cod > GetMoney()` the buttons are disabled: "You need 5g 20s for this COD." (COD_ALERT's meaning, GDD:956).
  - **Take all** on a COD letter goes through the same confirm with `AutoLootMailItem`. That is what the game does (GDD:978-991).
- **GM letters:** shown with a GM pill. Takes are allowed by hand; Collect next still skips them (MF:1557-1560).
- **"Confirm in the game's dialog"** shows in the letter footer while `S.confirm` is set (stranger's gold, T37).

**Not at a mailbox** (`Mail.IsOpen()` false):
- An empty state: "Visit a mailbox to read and collect your mail."
- A per-character list of waiting gold from `Mail.Waiting(charKey)` over `Data.CharsOnMarket()`: "Thrall: 120g in 3 letters, seen 2 days ago". This is the old `Mail.Open()` chat line, as a page.
- `Mail.Open()` (used by Overview `Overview.lua:495-506` and My auctions' "Collect from mailbox", `AH/MyAuctions.lua:1022-1024`) now opens this page. It no longer prints the chat line.

### 5.2 Send (Mail/Send.lua)

```
┌ Mailbox   [ Inbox | Send ]                                Open · at the mailbox ┐
│ Send mail                                                                 [⇄]  │
├──────────────────────────────────────────┬─────────────────────────────────────┤
│ To       [Thrall____________]  ▾ Thrall (alt) · Thrallina (guild) …            │
│ Subject  [Linen Cloth (20)__]                                    │ From your bags   │
│ Message  ┌──────────────────────────┐     │ [search______]   │
│          │                          │     │ ▣ Linen Cloth  x20 │
│          └──────────────────────────┘     │ ▣ Copper Bar   x12 │
│ (•) Send gold  ( ) COD    [ 12 ]g [ 50 ]s [ 0 ]c                   │ ▣ …          │
│ Attachments (3 of 12)                     │                  │
│ ▢x20 ▢x12 ▢  ▢  ▢  ▢                       │                  │
│ ▢    ▢    ▢  ▢  ▢  ▢                       │                  │
│ Postage 90c                   [  Send  ]  │                  │
└──────────────────────────────────────────┴─────────────────────────────────────┘
```

**To:**
- A `UI.Input` (maxLetters 77) with a suggestion popover (`UI.OpenPopover`, at most 8 rows) that opens as you type.
- Alts come first: `Data.CharsOnMarket()` without yourself, filtered to the same realm (or the realm left empty on Forever) and the same faction (cross-faction mail on Forever is **U**, T47). They are marked "alt".
- Then `C_AutoComplete.GetAutoCompleteResults(text, 8, cursor, true, AUTOCOMPLETE_LIST.MAIL.include, AUTOCOMPLETE_LIST.MAIL.exclude)` (ACD:35-47; AC:19-22, 106). The fallback flags are `0xffffffff` and `Enum.AutoCompleteEntryFlag.Bnet` (8). Each result's `priority` (`Enum.AutoCompletePriority`) labels the row: guild, friend, group, recent.
- Tab or Enter takes the first suggestion. Escape closes the list, then clears focus.

**Subject:**
- `UI.Input` (maxLetters 64).
- When empty, or still equal to the last auto-fill, it fills with the first attachment's name, plus " (N)" for stacks (MF:1329-1339).

**Message:**
- A multi-line edit box in a scroll frame (500 letters), built in `Mail/Send.lua` from `CreateFrame("EditBox")` / `ScrollFrame` with Theme tokens (D6).
- Clicking the empty area focuses it.
- If the cursor holds an item, clicking the message area attaches it (MF:1241-1246).

**Gold:**
- A `UI.Segmented` choice, **Send gold** / **COD**. COD is disabled unless there is at least one attachment and `C_Mail.IsCODEnabled()` (MID:51; MF:1322-1344).
- Amount in a `UI.MoneyInput`.
- Checks:
  - Send gold ≤ `GetMoney() − GetSendMailPrice()`.
  - COD ≤ 10,000 g (MF:10, 1447-1460), with an inline danger line when over.
- Dropping cursor money on the box adds it (`GetCursorMoney`, `DropCursorMoney`, MF:1482-1492; GCD:78).

**Attachments:**
- 12 slots (`ATTACHMENTS_MAX_SEND`, MF:4), in 2 rows of 6 at the minimum width and 1 row of 12 when there is room.
- Each slot reads `HasSendMailItem(k)` / `GetSendMailItem(k)` → name, itemID, texture, count, quality (MF:1294-1300). The tooltip is `GameTooltip:SetSendMailItem(k)` (MF:1502-1511; TID:944).
- **Empty slot:**
  - Click or drop with an item on the cursor → `ClickSendMailItemButton(k)` (MF:1494-1496).
  - Clicking an empty slot with no cursor item opens the bag picker's search.
- **Filled slot:**
  - Left click → `ClickSendMailItemButton(k, true)`, which takes the item back out to the bags (the `RightButton` form, MF:1495).
  - Right click does the same. Dragging picks it up (`ClickSendMailItemButton(k)`).
- `OnReceiveDrag` on the whole slots area → `ClickSendMailItemButton()` (first free slot, MF:1498-1500).

**Bag picker** (right column, `UI.ScrollList` with a search box):
- Rows come from `ns.Inv.BagSlots()` (`Inventory.lua:235-242`: bag, slot, itemID, count, link, quality, icon, bound, locked). Bound items and locked slots are left out.
- Name and count per row, plus the usual price from `ns.Prices` when known.
- Tooltip: `GameTooltip:SetBagItem(bag, slot)`.
- **Click:**
  1. `C_Container.PickupContainerItem(bag, slot)` (CD:420, not R).
  2. `ClickSendMailItemButton()`, in the same click.
  3. If the cursor still holds an item afterwards (`CursorHasItem`, GCD:18), the game refused it: `ClearCursor()` (GCD:10) puts it back, with the note "That item can't be mailed."
- Disabled when 12 slots are full.
- If T45 passes: while the Send page is shown, `SetSendMailShowing(true)` lets the player right-click items in their own bags too.

**Postage and Send:**
- Postage is `UI.Money` of `GetSendMailPrice()` (MF:1346), in the danger colour when more than `GetMoney()` (MF:1349-1353).
- **Send** is enabled when To and Subject are filled, the gold checks pass, no send or take is pending (`C_Mail.IsCommandPending`, MID:60) and no game confirm is up.
- **The click:**
  1. `SetSendMailCOD(0)`, `SetSendMailMoney(0)`, then `SetSendMailMoney(copper)` or `SetSendMailCOD(copper)`.
  2. Expect the ledger booking.
  3. `SendMail(to, subject, body, replyIndex)` (MF:1256-1279). `replyIndex` is passed only when the reply letter's signature still matches its index; otherwise nil.
- **States:**
  - "Sending…".
  - `SECURE_TRANSFER_CONFIRM_SEND_MAIL` → "Confirm in the game's dialog".
  - `SECURE_TRANSFER_CANCEL` → editable again.
  - `MAIL_SEND_SUCCESS` → clear the form, keep To (handy for several letters to one alt), "Sent to Thrall." After a reply, go back to the Inbox (MF:148-150).
  - `MAIL_FAILED` while a send is pending → editable, with the last `UI_ERROR_MESSAGE` text within 2 s (SystemDocumentation.lua:229) as the reason, else "The letter could not be sent."
  - `MAIL_SEND_INFO_UPDATE` (MID:133) → redraw the slots, postage and subject.
  - `MAIL_LOCK_SEND_ITEMS` / `UNLOCK` (MID:116, 162) → "Confirm in the game's dialog" for refundable items.
- **Not at a mailbox:** the form is disabled: "Visit a mailbox to send mail." (Drafts are not saved.)

## 6. Data flow with Gold/Mail.lua

`Gold/Mail.lua` stays the data layer and the one owner of the take machinery:
- inbox reading: `header`, `invoice`, `letterKind`, `groupOf`, `readInbox`;
- the pending gate: `S.pending`, `S.confirm`, `commandPending`;
- ledger Expect and the AH cut measure;
- `mailWaiting`;
- the post-hooks on the game's `TakeInboxMoney` / `AutoLootMailItem`, which skip our own takes through `S.ownTake`;
- the key buttons and the probe.

**Removed from it:**
- The side panel: `build`, `layout`, `anchorPanel`, `paintPanel`, `showPanel` and the panel half of `refresh`, about lines 617-841.
- The settings card (lines 1039-1113).
- The `mail.panel` listeners (lines 988-999).

`refresh()` keeps the status-bar segment and fires `MailChanged`.

**New read API** (no game state changes except `Letter` marking read):

| Call | Returns |
|---|---|
| `Mail.Letters()` | Array for this read: `{ index, sig, sender, subject, money, cod, days, items, wasRead, returned, canReply, isGM, kind, group, icon, firstLink, canDelete, minis = { {texture, count, quality} ×≤3 } }`. Built in `readInbox` (already on a 0.3 s debounce), never per frame. 50 letters × 16 `HasInboxItem` is about 800 cheap calls per inbox update. |
| `Mail.Find(ref)` | Re-resolves a letter after the inbox moved: the same index if its signature still matches, else the first letter with that signature, else nil. The signature becomes sender\|subject\|money\|cod\|items\|floor(days\*24). |
| `Mail.Letter(ref)` | Detail: `GetInboxText` (body, isTakeable, isInvoice), the invoice table, and the attachments `{ j, name, itemID, texture, count, quality, canUse, isCurrency }`. |
| `Mail.CanAct()` | `S.open and S.ready and not S.pending and not S.confirm and not commandPending() and not Mail.SendPending()`. |
| `Mail.Groups()` | Group counts for the chips (from `S.summary.groups`). |

**New actions.** Each one is called synchronously from our click, makes exactly **one** game call, sets `S.pending` (and the existing 4 s no-answer timer), and books the ledger before the call:

| Action | Game call | Ledger |
|---|---|---|
| `Mail.TakeMoney(ref)` | `TakeInboxMoney(i)` | `Expect(ledgerFor(t))`, as today (`Gold/Mail.lua:592-603`). |
| `Mail.TakeItem(ref, j)` | `TakeInboxItem(i, j)` | On a COD letter: `Expect("mailPlayer", { copper = cod, detail = sender })`, out. |
| `Mail.TakeAll(ref)` | `AutoLootMailItem(i)` with `S.ownTake = true` around it, so our own post-hook (`Gold/Mail.lua:1024-1026`) skips it | Gold as `TakeMoney`, plus the COD payment when COD. |
| `Mail.Return(ref)` | `ReturnInboxItem(i)` | none |
| `Mail.Delete(ref)` | `DeleteInboxItem(i)` | none |
| `Mail.CollectNextClick()` / `GoldNextClick()` | unchanged | unchanged |

- `MAIL_SUCCESS` (MID:152), `MAIL_INBOX_UPDATE` (MID:109), `MAIL_FAILED` (MID:99) and the secure-transfer events free the gate, as `Gold/Mail.lua:873-979` already does.
- `CLOSE_INBOX_ITEM` (MID:83) tells the Inbox page that the open letter closed.
- **One fix:** the `MAIL_FAILED` handler returns early while `Mail.SendPending()` is true. Otherwise a send failure within 3 s of a take is booked as a failed take (`Gold/Mail.lua:918-939`).

**Send ledger** (in `Mail/Send.lua`; Ledger.lua unchanged):
- Before `SendMail`: `ns.Ledger.Expect("mailPlayer", { copper = money + postage, detail = to, tag = "send"..n, ttl = 10 })`. `mailPlayer` is `dir = "both"` (`Gold/Ledger.lua:76`).
- `Retime(tag, 120)` on the secure confirm. `Retime(tag, 0)` on cancel or failure.
- Postage is booked with it under "Mail from players" (D4).

**Signals:**
- `MailChanged(open)`, existing, also fires after every letter list read.
- New: `MailSendChanged()`, from `Mail/Send.lua`, for its own redraws.
- Pages repaint on `ThemeChanged` through `Theme.Register`, as every page does.

## 7. API table

**Restriction status:**
- The generated docs mark **no** `C_Mail` function or mail event `HasRestrictions` or `SecureOnly` (MID).
- The legacy mail globals are not in the generated docs at all. Their existence comes from Forever's own UI (V-src). Whether *addon* code may call them without a hardware event is **U**. We call every one from our own click (or key press), one per press.
- `C_SecureTransfer.*` is **R** and never called.

| API / event | Use | Status + source | Restriction / notes |
|---|---|---|---|
| `MAIL_SHOW`, `MAIL_CLOSED`, `MAIL_INBOX_UPDATE`, `MAIL_SUCCESS(itemID)`, `MAIL_FAILED(itemID)`, `CLOSE_INBOX_ITEM(i)`, `MAIL_SEND_INFO_UPDATE`, `MAIL_SEND_SUCCESS`, `MAIL_LOCK_SEND_ITEMS(slot, link)`, `MAIL_UNLOCK_SEND_ITEMS` | Visit, inbox, takes, sends | V, MID:83-182 | none |
| `C_Mail.CanCheckInbox`, `HasInboxMoney`, `IsCODEnabled`, `IsCommandPending` | Refresh throttle, COD switch, gate | V, MID:11, 36, 51, 60 | none |
| `GetInboxNumItems()` → shown, total | Counts | V-src, MF:317 | read |
| `GetInboxHeaderInfo(i)` → packageIcon, stationeryIcon, sender, subject, money, COD, daysLeft, itemCount, wasRead, wasReturned, textCreated, canReply, isGM, firstItemQuantity, firstItemLink | List rows | V-src, MF:340, 583, 766 | read; type-checked per return (T31) |
| `GetInboxText(i)` → body, stationery1, stationery2, isTakeable, isInvoice, isConsortium | Letter view | V-src, MF:781 | marks read (T28); only on open and at take time |
| `GetInboxInvoiceInfo(i)` → type, item, player, bid, buyout, deposit, consignment, delay, etaH, etaM, count, commerce | Invoice block, cut | V-src, MF:790 | read |
| `HasInboxItem(i, j)`, `GetInboxItem(i, j)` → name, itemID, texture, count, quality, canUse, isCurrency | Attachments | V-src, MF:708, 712 | read |
| `GetInboxItemLink(i, j)` | (not used) | **Absent** from source and docs | Use itemID / `firstItemLink` instead |
| `InboxItemCanDelete(i)` | Delete or Return | V-src, MF:399, 1049 | read |
| `TakeInboxMoney(i)` | Take gold | V-src, MF:1650 | one per press; may raise the secure confirm (T37) |
| `TakeInboxItem(i, j)` | Take one; pays COD | V-src, MF:1175, 1653; GDD:968 | one per press (T41, T42) |
| `AutoLootMailItem(i)` | Take all of one letter | V-src, MF:478; GDD:983 | one per press (T41) |
| `ReturnInboxItem(i)` | Return to sender | V-src, MF:1125 | one per press, after the confirm (T41) |
| `DeleteInboxItem(i)` | Delete | V-src, MF:585, 1122; GDD:998 | one per press, after the confirm (T41) |
| `CheckInbox()` | Not called (the parked frame refreshes itself) | V-src, MF:244, 486 | n/a (T50) |
| `CloseMail()` | Our close | V-src, MF:50, 102 | T40; fallbacks in §3.5 |
| `C_PlayerInteractionManager.ClearInteraction(type)` | Close fallback | V, PlayerInteractionManagerDocumentation.lua:11 | none (T40) |
| `SendMail(to, subject, body, replyMailID)` | Send | V-src, MF:1278 | from our Send click (T43) |
| `SetSendMailMoney(c)`, `SetSendMailCOD(c)` | Gold / COD | V-src, MF:1259-1270 | state setters in the same click |
| `GetSendMailMoney()`, `GetSendMailCOD()` | Probe | V-src, `Blizzard_MoneyFrame/Shared/MoneyFrame.lua:127, 144` | read |
| `ClickSendMailItemButton(slot, clear)` | Attach, detach | V-src, MF:1495, 1499 | T44 |
| `HasSendMailItem(k)`, `GetSendMailItem(k)` → name, itemID, texture, count, quality | Slots | V-src, MF:1294, 1297 | read |
| `GetSendMailPrice()` | Postage | V-src, MF:1346 | read |
| `SetSendMailShowing(bool)` | Right-click-to-attach | V-src, MF:56, 208, 216 | **U** for addons (T45); off on hide and in the fail-safe undo |
| `C_AutoComplete.GetAutoCompleteResults(...)` → `{ name, priority, bnetID }` | To suggestions | V, ACD:35-47 | `SecretArguments = AllowedWhenUntainted`; our arguments are plain strings (T47) |
| `AUTOCOMPLETE_LIST.MAIL`, `Enum.AutoCompleteEntryFlag` | Flags | V-src AC:106; V `AutoCompleteSharedDocumentation.lua` | fallbacks in §5.2 |
| `C_Container.PickupContainerItem(bag, slot)` | Picker | V, CD:420 | not R |
| `C_Container.GetContainerItemInfo` (`.isBound`, `.isLocked`) | Picker filter (through Inventory.lua) | V, CD:192, 766-781 | read |
| `CursorHasItem`, `ClearCursor`, `GetCursorMoney`, `DropCursorMoney` | Drops | V, GCD:10, 18, 78; DropCursorMoney V-src MF:1490 | none |
| `GameTooltip:SetInboxItem(i, j)`, `:SetSendMailItem(k)`, `:SetBagItem(b, s)` | Tooltips | V-src MF:494, 1158, 1506; TID:356, 944; `TooltipDataHandler.lua:530-531` | none |
| `SECURE_TRANSFER_CONFIRM_TAKE_MAIL_MONEY`, `SECURE_TRANSFER_CONFIRM_SEND_MAIL`, `SECURE_TRANSFER_CANCEL` | Confirm states | V, STD:125-145 | `C_SecureTransfer.*` are R: never called |
| `UI_ERROR_MESSAGE` | Send failure reason | V, `SystemDocumentation.lua:229` | read |
| `UpdateUIPanelPositions(frame)`, `GetUIPanel("left")` | Relayout after parking | V-src, UPM:1192 | out of combat only |
| `MAIL_REPLY_PREFIX`, `ATTACHMENTS_MAX_SEND`, `ATTACHMENTS_MAX_RECEIVE`, `MAX_COD_AMOUNT` | Strings, limits | V-src MF:3-10, 1095 (the prefix is a GlobalStrings value: **U**) | fallbacks "Re:", 12, 16, 10000 |
| `DaylightUI.API.GetSetting("Mailbox", "enabled")` | Step aside | `Custom Map Skin/DaylightUI/API.md:601-608`, module name from `DaylightUI/Mail/Module.lua` | **U**, pcall-guarded (T49) |

## 8. Fallbacks and new in-game tests (T38-T53)

| Test | What | Fallback if it fails |
|---|---|---|
| **T38** | Parked `MailFrame` stays shown, alpha 0, scale 0.01, no mouse; the mail session stays open; probe `IsProtected()`, point and strata; other panels open beside it without a gap. | If parking closes the mail: the owner falls back to the game's window, with one line, and the setting is kept for a fix. |
| **T39** | Order of `MAIL_SHOW` vs `MailFrame` `OnShow`; no visible flash of the game's window. | The `After(0)` re-park (already in the design). |
| **T40** | `CloseMail()` from our close, Escape and the toggle key closes the mailbox; `MailFrame` hides and unparks with no flash. | `ClearInteraction(MailInfo)`, then `HideUIPanel(MailFrame)` out of combat. |
| **T41** | `TakeInboxMoney`, `TakeInboxItem`, `AutoLootMailItem` (gold and all items in **one** press; what happens when bags fill mid-letter), `ReturnInboxItem` and `DeleteInboxItem` from our clicks: no `ADDON_ACTION_BLOCKED` or forbidden. | Any call that is blocked: its button is disabled with "Use the game's window for this" and the this-visit swap (D11). Take all falls back to one item per press. |
| **T42** | COD: `TakeInboxItem` and `AutoLootMailItem` on a COD letter pay and take with no game dialog; the ledger books it out. | COD letters become read-only in our view, with a this-visit swap. |
| **T43** | Send: `SetSendMailMoney` / `SetSendMailCOD` / `SendMail` (with and without the 4th argument) from our click; `MAIL_SEND_SUCCESS`, `MAIL_FAILED` and `UI_ERROR_MESSAGE`; the stranger confirm dialog shows above our window and its cancel works. | Without the 4th argument: always nil. If the send is blocked, Send is disabled and the swap is offered. |
| **T44** | `PickupContainerItem` + `ClickSendMailItemButton()` in one click; drop on a slot; clear a slot; a soulbound item is refused and the cursor is cleared; `MAIL_SEND_INFO_UPDATE` fires. | Drag-and-drop only, with picker clicks that put the item on the cursor ("drop it on a slot"). |
| **T45** | `SetSendMailShowing(true)` from our page makes right-click on a bag item attach it; `false` restores normal right-click. | Don't call it; picker and drop only. |
| **T46** | After a send, `SendMailFrame_Reset` focuses the parked `SendMailNameEditBox`: does typing go into it? | The `ClearFocus` check on `MAIL_SEND_SUCCESS` (in the design); if the focus still sticks, also re-focus ours a frame later. |
| **T47** | `GetAutoCompleteResults` returns guild, friends, recent and account characters on Forever; alt realm and faction filtering with Forever's empty realm names. | Alts and the typed name only. |
| **T48** | Owner swap mid-visit both ways (with a letter open in the game's window); swap-back button placement; this-visit handover. | Swaps apply at the next visit, with one line. |
| **T49** | DaylightUI's mailbox detection and step-aside; Postal and TradeSkillMaster make-way. | Detection by `C_AddOns.IsAddOnLoaded` names, plus `parkedByOther`. |
| **T50** | More than 50 letters: the parked frame keeps loading more during the visit, and our list follows. | A **Refresh** link, enabled when `C_Mail.CanCheckInbox()`, that calls `CheckInbox()` from the click. |
| **T51** | Text fit at 940 × 600 and font 18 on both pages: header rows, list rows, letter buttons, form, picker. | Wrap rules in §5; shorter labels. |
| **T52** | Ledger: no double booking for our `AutoLootMailItem` (post-hook skip); gold sent plus postage arrives as one `PLAYER_MONEY` change, booked "Mail from players"; COD payment. | Book the send by the delta with the recipient as the detail. |
| **T53** | Escape with the parked `MailFrame` and our window both shown closes both, and the mail closes once. | n/a (behaviour only). |

## 9. File split and .toc order

| File | Owner of | Est. lines |
|---|---|---|
| `Gold/Mail.lua` (edit) | Data layer: reading, kinds, `Letters` / `Find` / `Letter`, actions, pending gate, ledger, waiting, post-hooks, key buttons, probe `mail`. The panel and card are removed. | ~1000 |
| `Mail/Takeover.lua` (new) | Owner, decide, park and unpark (`MailFrame` + `OpenMailFrame`), relayout, close, swap-back button, swap popover, this-visit swap, nav group "mail", group note, `MAIL_SHOW` / `MAIL_CLOSED` view handling, `UseGameWindow` / `UseCoffersWindow`, probe `mailtake`. | ~500 |
| `Mail/Inbox.lua` (new) | Inbox page: header, chips, list, letter view, confirms, the not-at-a-mailbox view. | ~1100 |
| `Mail/Send.lua` (new) | Send page: form, suggestions, message box, gold/COD, slots, bag picker, send flow and its events, focus fix, probe `mailsend`. | ~950 |
| `Data.lua` (edit) | `owners.mail` default, retire `mail.panel`. | +15 |
| `Setup/Settings.lua` (edit) | "Mailbox window" owner card (with the cut line); drop the old Mailbox card. | +45 / −5 |
| `Core.lua` (edit) | Probe `core` line for DaylightUI Mailbox / Postal / TSM; slash `mail` registered from `Mail/Takeover.lua` via `ns.RegisterSlash` (no Core change needed beyond the probe line). | +3 |
| `README.md`, `CurseForge.md` (edit) | The "Mailbox helper" sections become "Mailbox"; the file table; the slash list; probe sections `mailtake`, `mailsend`; the Settings line. | |
| `Bindings.xml` | Unchanged (Collect next / Gold next keep their names). | 0 |

**.toc order** (after `Gold\Mail.lua`, which they build on, and before Overview and Setup, which call them):
```
Gold\Ledger.lua
Gold\Mail.lua
Mail\Takeover.lua
Mail\Inbox.lua
Mail\Send.lua
Gold\LedgerPage.lua
Gold\Insights.lua
Overview.lua
...
Setup\Settings.lua
```
- Tables: `ns.Mail` (created in `Gold/Mail.lua`), with `ns.Mail.Takeover`, `ns.Mail.Inbox` and `ns.Mail.Send`.
- No new globals besides the two existing key buttons.
- `UI/Window.lua` needs no change: `RegisterNavGroup` / `RegisterPage` cover it.
- `UI/Widgets.lua` gains nothing unless D6 picks a shared `UI.TextArea`.
- `## Version` stays 0.3.0 (Nick's call: this lands before 0.3.0 ships).
- The `## Notes` line gains "the mailbox".

## 10. Rules kept (checklist for the build)

- `local ADDON, ns = ...` everywhere. No assignment to Blizzard globals or methods; only `ns.HookScript` / `ns.HookSecure`.
- Every script, event, signal and timer goes through `ns.Guard` (`UI.Script`, `ns.On`, `ns.Listen`).
- Park, unpark and the swap-back button run out of combat only (`ns.AfterCombat`). In combat at `MAIL_SHOW`, the game's window is left alone.
- Every park records an undo. `SetSendMailShowing(true)` records an undo that sets it false.
- Restricted calls only synchronously inside our own click or key press, one per press. Confirm popovers call inside their pick (`UI/Widgets.lua:2384-2391` is synchronous).
- Values from mail calls go through `num` / `str` / `flag` (secret-safe, `Gold/Mail.lua:93-106`).
- Chat only through `ns.Print`, at most one line per event.
- Icon buttons have tooltips. Text fits at the minimum window and font 18. Pages repaint on `ThemeChanged`.
- Each edited file is re-read, then `node C:/Users/nickt/AppData/Local/Temp/claude/s/885818604216/scratchpad/luaparse51.js <files>` is run until it reports ok with no new global writes.

## 11. Build split

**One chunk** (per "big chunks, not slices"): Takeover, Inbox, Send, the data-layer changes, Settings and Data, docs. Nothing has to land first:
- The unverified calls (T41-T45) are each behind a fallback inside the chunk.
- The swap covers anything the game blocks.

The in-game checklist covers T38-T53 plus regressions:
- Collect next / Gold next keys.
- AH cut measured.
- Overview mail move.
- My auctions "Collect from mailbox".
- Ledger booking.
- `/coffers probe mail`, `mailtake` and `mailsend`.

## 12. Decisions for Nick (recommended defaults in bold)

| # | Question | Options |
|---|---|---|
| D1 | DaylightUI has its own mailbox window (its "Mailbox" module). | **Add a "DaylightUI" choice to `owners.mail`, as for the AH and professions (disabled unless its mailbox is on).** / Keep only Coffers and the game's, and silently step aside when DaylightUI's mailbox is on. |
| D2 | Postal, Postalmax or TradeSkillMaster loaded (they build on the game's `MailFrame`). | **Make way: the game's mailbox opens, with one chat line and a note on the Settings card.** / Take over anyway (their buttons are hidden while parked). |
| D3 | Confirm for Delete and Return. | **Confirm both, always (a small menu, like the swap icon).** / Confirm only when gold or items remain (the game's rule). |
| D4 | Postage in the ledger. | **Book it with the letter under "Mail from players" (no ledger change).** / A new "Postage" source (needs `Gold/Ledger.lua`). |
| D5 | Recent recipients. | **Not saved: alts plus the game's autocomplete (guild, friends, recent players).** / Save the last 10 per character. |
| D6 | Multi-line message box. | **Built inside `Mail/Send.lua` from our tokens.** / A shared `UI.TextArea` in `UI/Widgets.lua`. |
| D7 | Where "Mailbox" sits in the nav. | **After the Auction House (order 25).** / After Gold (order 45). |
| D8 | Welcome. | **No new step; Coffers by default.** / Add the mailbox to Welcome's owner step. |
| D9 | `settings.mail.panel`. | **Deleted once (it has no meaning now).** / Left in the file. |
| D10 | When you pick the game's mailbox, the side helper is gone. | **Keys, ledger booking and the Coffers button only.** / Keep the old side panel for the game's window. |
| D11 | The swap menu's middle option. | **"Game window, this visit only"** (no setting change; covers report spam, letter copies). / Only "from now on" and "keep". |
