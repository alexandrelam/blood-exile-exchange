# blood-exile-exchange

**Assay**

A small Windows price checker for Path of Exile 2. Written from scratch in Blood with Blood UI. Inspired by [Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2).

## Use

1. Start Assay.exe and wait for the league and modifier list to load. Check the league field. Assay selects the current softcore challenge league. If Trade is unavailable, it uses the last successful lookup saved in `%LOCALAPPDATA%\Assay\league.txt`, or Conquerors of Wraeclast on first launch. You can manually override the league for the session.
2. Run PoE 2 in English, preferably in windowed or borderless mode, at the same Windows privilege level as Assay. Hover an inventory or stash item and press **Ctrl+D**. Keep the pointer over the item while it copies.
3. The first search uses the base type and equipment rarity, plus the name for a unique. Assay enables up to three relevant filters at 80% of the displayed roll, rounded down to the displayed precision with a minimum of one unit. It prioritizes total defences, movement speed on boots, and common offensive rolls on weapons. Local defence modifiers stay off when totals are available. It shows up to eight online asking prices sorted by Trade. These are individual offers in the seller's currency. There is no conversion or sale history.
4. Click a filter to toggle it. A suggested number in the Max column is inactive until clicked. Click it to apply roughly 120% of the roll, rounded up and at least as high as your minimum. Click the **Max** heading to apply suggestions to all selected rows. Manually entered or cleared maxima are preserved. Negative or multi-value rolls require manual bounds. Entering a minimum or maximum selects the modifier automatically. Leave either bound blank for an open range. Use **Check prices** to refresh, then **Open on Trade** to see that search in the default browser.
5. Minimize to keep listening. Closing the window exits.

If the shortcut misses, copy the item with **Ctrl+C** in game and click **Read clipboard**. The shortcut checks for the exact foreground title `Path of Exile 2` and sends a C keystroke while Ctrl is held. Like the game's usual copy action, this replaces clipboard contents.

## Limits

Designed for English equipment text. Numeric rolls match the current Trade templates. Advanced roll ranges remain visible in labels. For example, +77(57-77) uses 77 for suggestions and matching. Ambiguous or unmatched numeric lines are marked unavailable. Complex multiline, conditional and special item formats may be missed. Magic bases use the longest matching item type. The first magic item can take longer to load. There is no bulk exchange support.

Assay uses Windows WinHTTP for the trade site's public endpoints. Search requests contain the league, item identifiers, rarity and selected stat filters. The app does not require credentials, read game memory or store clipboard history. The trade website may change, throttle requests or require sign-in. When Trade rate-limits a request, Assay counts down the remaining minutes and seconds. It uses the numeric Retry-After header when available and labels a 60-second fallback as estimated. Click **Check prices** during the wait to queue a search for when the timer expires. Editing filters cancels that queued search without resetting the countdown.

## Build

Tested on Windows x64 with Blood 0.0.26, LLVM, MSVC Build Tools and Windows SDK. Make sure clang and lld-link are on PATH.

```powershell
blood pkg fetch
blood test
blood check
blood lint
blood build -o Assay.exe
```

- `windows.blood` handles keyboard, clipboard, window activation and opening links.
- `item.blood` matches modifiers and builds search JSON.
- `http.blood` and `trade.blood` handle HTTPS, search and listing retrieval. `cooldown.blood` tracks the retry deadline.
- `view.blood` defines the UI. `main.blood` handles events and discards results for outdated filters.

Assay is independent and unaffiliated with Grinding Gear Games.
