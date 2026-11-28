# Changelog

## 2.6.7 (2026-11-28)

- HW Deck can no longer get stuck while it closes or starts itself again. When its page's graphics part crashes (as it can when the PC runs out of memory), HW Deck starts a new copy of itself and closes the old one; if that close got stuck, the window stayed "Not Responding" and the new copy gave up waiting. Now a close that is still stuck after about 20 seconds ends itself, and the new copy starts.
- On the way out, the history, the settings and the warning log are saved first, before anything that can get stuck, so a stuck close loses nothing.

## 2.6.6 (2026-11-20)

- The spare battery reads between the few steps the base station reports, as the headset's battery does since 2.6.3: a flat battery put in to charge starts at 1% instead of 12% and climbs as it charges. Its number is kept across a restart of the app, and a battery swapped out of the headset starts from the headset's last number.
- The headset's ready-made pages Gamer, Load watch and Steps show CPU use and GPU power; they showed -.
- Warning history with nothing to show: its icon sits centred above the words, instead of beside them with a hand pointer.
- The small graph shown on hover over a fan or fps cell shows its "bad when below" line when it sits just under the readings, as the popup does; it was left off the scale.
- The speed test's history is saved the safe way, so a power cut while it saves can't empty it.
- The app's log no longer loses lines when two parts of the app write at the same moment.
- About 1,000 lines of unused code are gone, and some of the work done every second is lighter.

## 2.6.5 (2026-11-20)

- A graph's unit keeps the same gap from its scale's numbers as a short unit does: "RPM" no longer touches "1,200". The fan curve chart in a fan's popup has the same left margin as the graph above it, so their scales line up, and the small graph shown on hover makes room for wide numbers.
- A fan's warning says what its curve wanted and at what temperature, for example "37% under its curve, 2250 RPM at 85 °C GPU Hot Spot Temperature", recorded at the moment of the warning.
- Warning history, a fan's row: its lines read "within 30% of its curve" (its own tolerance), the chart shows a dashed line of what the curve wanted each minute from the temperature it follows, the time off the curve is shaded, and pointing at a minute shows the curve's speed beside the fan's.

## 2.6.4 (2026-11-19)

- The Bottleneck popup has the same time slider as the other graphs: the wheel zooms where the pointer is, a drag moves back and forth, a double click shows the whole range again, and the slider itself can be dragged. The split under the chart and its times follow what is in view, and the times are clock times, as on the other graphs.
- Customize > Headset: a spare battery's Empty state shows its word at 1x by default, with its icon dimmed beside it. A size picked for it, Auto included, still wins.
- Small grey text (the dates and week letters in Sessions, column heads, the Off and -- placeholders, the title clock, the lines of a Grid) is a little lighter and follows the theme, so it stays readable.
- Customize > Look in a small window (720 x 480): the sliders show their names in full.
- When the page's browser and its graphics process stop, each is started again on a count of its own, so one can't use up the other's tries.

## 2.6.3 (2026-11-18)

- Upload now is the Internet tile's twin: it reads Upload, has the same icon and one decimal, shows the download speed under its number (the speed test's seconds while one runs) and opens the same popup, with Test now.
- Customize > Headset: a reading with states (Empty, Off, Charging, Low, No data) has a State row. Each state has its own look, set and previewed on its own, without changing the normal one.
- The headset's battery reads between the few steps the base station reports, instead of jumping from step to step, and counts as low only in the last step, when the headset itself starts to beep.
- After the spare battery goes in or out of the base station, the headset page is drawn again, so it is never left out of place.
- Accented letters show on the headset's screen; they were drawn as spaces.
- A number caught part way through a roll stays inside its line; the digit going out showed above the others.
- Renaming a category in its header gives a roomier box inside the category's frame, and the side panel's name follows as you type (and the header follows the panel).
- A change made just before closing the app, or just before Windows shuts down, is saved.
- If the settings or the headset page can't be saved (a full or failing disk), it tries again and says so. A data file that can't be read is kept aside next to it instead of being replaced.
- Customize > Headset: switching a piece to Clock keeps its rows in view in small windows. Customize > Look: with Spectrum on, picking a tone no longer makes the Palette row taller and push the rows under it down.
- The speed test's Test now keeps its word while a test runs (its tip says Testing), and a greyed-out button has a faint hover of its own instead of none.
- The update notes for 2.6.0, 2.6.1 and 2.6.2 now show after updating; they were missing.
- Every release is now installed, started and uninstalled on a clean Windows machine before it is published.

## 2.6.2 (2026-11-17)

- Look > Animation speed sets how fast everything moves: Slow, Normal (the default), Fast or Super fast. Popups, folds, glides, number changes and graphs all follow it; spinning fans and live counts keep their pace. It is dimmed while Animations is Off.
- A tile no longer flickers up and down when the mouse rests on its bottom edge.

## 2.6.1 (2026-11-17)

- The headset's clock has an icon of its own, so its Label on Icon draws a small clock instead of the word TIME. It can be redrawn in the icon editor like the others.
- The clock on every ready-made page starts with its Label Off.

## 2.6.0 (2026-11-17)

- Customize > Headset has the headset's own settings: Volume, Noise control (with Transparency), Equalizer and its Gain, Mic volume, Sidetone, Mute light and Auto Off. They are read from the base station and sent to it as you change them; with SteelSeries GG open they show read only.
- The headset keeps pages, not themes: Save keeps the open page, and the themes saved in 2.5 became pages. The ready-made pages are grouped by kind, with new Free ones (Watch, Sidebar, Hero, Twin, Ticker).
- A page is a Grid or Free. On a Free page the pieces sit anywhere at any size: drag a piece to move it, its corner to resize it, the arrow keys to nudge it, and Add piece for a new one. A look at Grid and back keeps the Free page as it was.
- Inside a piece, the number, its unit and its icon each have their own size and place, the number's size can be set in pixels (Auto by default) and its decimals, and the label sits beside, above or below it.
- The Clock piece has 12 h, seconds, a date under or beside it (as a day, short, in numbers or as a weekday), a label and Inverted. In a cell too small for all of it, it leaves out the date, then the seconds, then the label, instead of drawing nothing.
- Every reading can show an icon as its label.
- Shows and Second line pick a reading from one list with two tabs: Layout (the readings in your cells) and Storage (every reading). Sessions > Customize adds a reading from the same list.
- Paste puts the copied page in place of the open one; Duplicate and + name the new page Page 2, Page 3 and so on.
- The four digit designs (Blocky, Strokes, Thick strokes, Seven segments) each show as a big number in their pictures. On Auto, Strokes, Thick strokes and Seven segments pick their size in 1 px steps, give pieces in cells of one size the same size, and keep clear of the cell's edges. Switching the design makes a piece's own size smaller when it no longer fits.
- A battery piece's Low below is a percentage or Auto; Yellow at and Red at are gone from battery pieces.
- Screen Off, Original and Custom play the base station's own switch off and switch on in the picture. The base station's screen recovers by itself when it gets stuck; Refresh is still there to do it by hand. Faster volume wheel is always listed.
- Look > Number switch picks how numbers change: Roll (the default), Slide, Fade, Flip, Count or Snap (no animation), each shown live. It works with Animations on Full. A number gaining or losing a digit now changes the same way instead of jumping.
- Settings > Calmer during games has a second switch, Even with the game in the background, that keeps animations Minimal the whole time a game runs. It is off by default.
- Customize: rows inside an opened section are more compact, short choices sit beside their names, rows that come or go fold away and grow in, and a row that changes height eases to it. What opens after a click comes into sight: a section, a new piece, a new page, a piece brought back by Undo (picked again).
- Small windows: Customize's rows put their choices under their names when there is no room, the Look tab fits at 720 px wide, Sessions and Warning history put the time under the name when both do not fit, and a row of page tabs fades at the edge where there are more.
- On and Off are written with a capital everywhere.
- Fixes from a full test pass: the icon editor's tiles no longer fly about, Customize's motions no longer jump or stop short, and many smaller ones.

## 2.5.1 (2026-11-15)

- Sessions and Warning history: with Popups on View, a day's heading drew a line over the top edge of its first session, past the session's rounded corners. The line is gone; the heading still gets its background while it stays on top as the list scrolls.

## 2.5.0 (2026-11-15)

- SteelSeries Arctis Nova Pro Wireless: with its base station connected, HW Deck reads the headset's battery and the spare battery's, as two readings under HW Deck in Storage ("Headset battery", "Spare headset battery"). They are listed only once the base station is found, so nothing changes for anyone without one. SteelSeries GG is not needed.
- The Headset cell: the headset's battery as its value, the spare's under it, "charging" while it charges.
- The base station's screen can show a page of your own: pick Custom for Screen in Customize, under its Headset tab, which is there only once the base station is found (the Headset cell's popup has a button to it). Original gives the base station its own screen, Off keeps it dark. SteelSeries GG has to be closed while it does: GG owns the screen otherwise. The page moves by a pixel every minute and goes dark while the PC is locked or idle, against burn-in.
- A page is built from rows of pieces: the clock, the batteries, the volume, the CPU and GPU temperatures or any reading in your cells, each drawn as a number, a bar, a ring, a knob or a graph. Up to six pages, in turn every few seconds if you like, with a start up and a shut down animation to pick from eight. Customize shows the page as the base station draws it at the top of its right column; the settings take the left column, folded away under bars that say what is in them.
- Pages are picked the way Look's themes are: ready-made pages by kind (Essentials, Clock, Temperatures, Graphs), every one showing the headset, its spare and the volume. Point at one to see it on the big picture, click it to start from it (Undo gives yours back). Once you change it, Save keeps it as a page of your own under Saved: pick it again any time, double-click its name to rename it, its x deletes it.
- Customize: a new window, opened by its button beside the gear, for everything about how HW Deck looks. Look (the theme and its colours) moved there from Settings, and so did the headset's pages, each under its own tab. The picture sits at the top of the right column with the themes or ready-made pages under it, and the settings take the whole left column. Its undo and redo buttons take back and repeat the changes made in it, and so do Ctrl+Z and Ctrl+Shift+Z while it is open.
- Dropdown lists fade in as they open and out as they close, instead of appearing and vanishing at once (not with animations Off).
- Numbers, rings and knobs side by side share one text size, picked for the widest value they can show, so a 100% is as big as the 62% beside it and a number keeps its size as it changes. A number's label sits beside it, or above it if you pick that under Text. A ring's or knob's number sits in its middle, its icon under it. While a battery charges, its bolt takes its icon's place every other second. A number that shares its row with another piece keeps its label and its value together in the middle of its place; alone in its row, the label sits at the left and the value at the right.
- A page of the base station's screen has Shows: Always, While gaming or Not while gaming. The pages that fit take turns. A page is removed with the x on its tab, and its settings sit right under the picture, before the picked piece's.
- The lists of themes and of ready-made pages show a scrollbar.
- Each piece has its own settings: label text, text size, alignment, decimals, unit, and a yellow and a red level (past yellow the piece turns over, past red it blinks). A graph can be a line, a smoothed line, steps, a filled area, bars or dots, with its own low and high, and a second reading dotted beside it. A level or a low and high is a number of its own or None / Auto, as Keep sessions' Days or Forever.
- On the page's picture, drag a piece to another place, or onto another piece to swap the two, and drag the picked piece's corner to change its width and its row's height. A click on the picked piece, or beside the pieces, lets it go.
- The update notes after an update sit at the top left, under the title bar, each at its own size, so the close button stays in the same place from one note to the next.
- Overview fits the window at any size: it fills it to the bottom, its rows and graphs taking the spare room, and makes its text smaller before it would scroll. On a narrow window the computer's name stays in the title bar.
- Storage has an HW Deck chip (the readings HW Deck makes itself: game fps, internet, the headset) and an FPS chip (every frame rate in one place), and Volt and Current are one chip, Volt & amps.
- A speed test's row shows where the test server was as soon as the test ends.
- A popup's list of readings skips one whose sensor is gone instead of stopping there.
- Every section of Customize starts folded each time it opens; what you open stays as it is while you move between its tabs.
- Clicking a piece on the picture picks it: its settings open in one panel, the column scrolls to them and the outline on the picture glides to the piece. Click it again, beside the pieces, or press Esc to let it go.
- Colours are picked in a small editor that opens under the colour you click, with tones, your saved colours, the recent ones, a hex box and any colour.
- Moving between Customize's tabs, opening the window and picking a piece glide instead of jumping (shorter with Minimal, none with animations Off).
- Every slider in HW Deck has the same thin look, its value beside it.
- The headset: ready-made themes (Everyday, Big numbers, Round, Gauges, Compact, Time first, Graphs, Night clock, Spotlight, Gamer, Digital, Load watch, Dotted, Steps, Bold) and up to 12 of your own, saved, exported and imported as .headset.json files. A new install starts on Everyday.
- The headset's pages sit in tabs like a browser's: + adds an empty page and opens it (six at most), and a page can be duplicated, copied and pasted. A page is a grid of up to six rows and six columns, with its gap and its lines.
- Icons: draw your own for the headset, the spare, the speaker, mute, charging, the CPU, the GPU or a reading, on a zoomed grid with mirror, flip, nudge, invert and clear.
- A battery piece says what it shows while the battery is off or empty (a word, your own word, a dash or nothing) and while it charges (blinking, steady or hidden).
- Screen in Customize > Headset: Off, Original (the base station's own screen) or Custom. Refresh beside it restarts the base station's screen if it gets stuck. A Brightness slider sits under it.
- Faster volume wheel (Experimental, with Custom): the volume shows on your page sooner as you turn the wheel. Needs the PC base station with firmware 1.29.27.
- When the base station is found for the first time, a dot on Customize's button and on its Headset tab, and a short message, point to it. Both go once the Headset tab is opened.
- The Xbox base stations (USB 1038:12E5 and 1038:225D) are recognised too. Only the PC base station (1038:12E0) has been tested.

## 2.4.8 (2026-11-12)

- Internet: what this PC downloads and uploads right now, in Mbit/s, as two readings under HW Deck in Storage ("Download now", "Upload now"). They come from Windows' own counters for the network adapter the internet goes through, so reading them sends nothing.
- The Internet cell: download now as its value, upload now under it, the graph of download. Its popup names the adapter and its link speed.
- A speed test, off until you turn it on in Settings (a new section, Internet). It measures download, upload and ping with Cloudflare's speed test, or with the nearest LibreSpeed server when Cloudflare refuses. A test takes about 10 seconds and uses up to 0.4 GB. It runs on Test now in the Internet cell's popup and every 4, 8, 12 or 24 hours, or only on Test now. A timed test is skipped while a game runs or while the PC is already using the line, and tried again 30 minutes later. The popup shows the last result, when the next test runs and the list of tests. Nothing is sent to a test server while the switch is off.
- While a test runs, download and upload count up live and draw their speed as a small graph inside their box, and the bar under them fills steadily. When the test ends, its row in the list turns into the result.
- The list of tests reads in columns: when, the city of the test server, ping, download and upload, the order the test runs in. The last result's three numbers follow the same order.
- The Starter adds the Internet cell in its own category, Network.
- The Bottleneck popup's text is shorter, and its graph shows a new range at once instead of drawing in from the left (with the games at the right end of a long range, it stood empty for a moment).
- A predicted fan's popup calls its curve "fan curve", as a measured fan's does.
- A popup without a graph of its own, such as Bottleneck's, could scroll a little with everything in sight after you had pointed at another popup's graph. It no longer does.
- A long unit over a popup graph's scale, such as Mbit/s, sits clear of the scale's top number.

## 2.4.7 (2026-11-11)

- The window can be moved by its title bar while a popup is open: press and drag there and the popup stays open. A click there still closes the popup, as a click anywhere beside it does. Before, the window could not be moved until the popup was closed.
- A cell can be up to 3 rows tall, 2 before: by its corner, the arrow keys, the height box and its buttons.
- The 12V-2x6 connector's popup shows each pin's voltage between its current and its power, on cards that report it.
- Readings no longer show "not available now" for a moment when HWiNFO rebuilds its list of readings. HWiNFO reports a shorter list for an instant while it does; HW Deck now takes a shorter list only once it is still there a second later. The log has a line whenever the list of readings changes.
- Edit mode:
  - The line that shows where a dragged cell will go is drawn where the cell lands. Beside a full row it used to mark a place the cell could not take, and the cell landed somewhere else or went back. Where a cell can only stay in its own place, no line is shown.
  - A cell sized by its corner lines up its bottom edge with other cells' bottom edges, and its right edge with their right edges. It could catch the top of the next row beside it and end a little taller than whole rows, which left the row under it split in two.
  - A cell held at the height where its column ends level with the one beside it stays there. It could jump to another, much smaller height at which the columns are level too.

## 2.4.6 (2026-11-11)

- A cell's popup opens as a plain box: it grows out of the cell you clicked, and its content fades in once the box is out. Closing, the content fades first and the box goes back into the cell. The 2.4.5 motion drew an enlarged copy of the cell over the popup on the way.
- Edit mode:
  - After a cell is dragged its settings open again, for the cell that was dragged. Dragging a cell other than the selected one used to leave them closed, through every later drag.
  - Storage and the settings move out of the way while a cell's corner, a column's line or a row's line is held, and come back when it is let go, as they already do while a cell is dragged.
  - The view keeps fitting the window while a cell, a column or a row is being sized. It used to be fitted only when the handle was let go, so everything moved at once then.

## 2.4.5 (2026-11-10)

- Keep HWiNFO sharing and Accurate game fps are on from the start. The installer sets both up in the one Windows prompt it asks anyway, and an update does the same.
- Settings asks Windows for permission less often: Keep HWiNFO sharing turns off and on, and Restart HWiNFO runs, without a prompt.
- HW Deck does its admin work itself, without hidden PowerShell scripts, which Windows Defender could take for malware. Update now goes the same way: the installer closes HW Deck and opens it again when it is done.
- On an administrator account, Update now and the PowerShell install start Windows Installer with admin rights themselves, so the Windows prompt shows Windows Installer and its publisher, Microsoft, instead of an installer file from an unknown publisher. HW Deck still opens without admin rights, also from the installer's last page.
- Accurate game fps turned off stops counting; the permission it needed stays until HW Deck is uninstalled.
- A cell's popup grows out of the cell you clicked and goes back into it when it closes.
- Settings > Look:
  - On Mono the accent box folds away, and edit mode's selection is white.
  - The palette dropdown shows each palette's colours at the right end of its row.
  - The preview draws the 12V-2x6 connector's pins in the previewed theme's colour.
- Undo, redo and moves: the view no longer comes back smaller with an empty band under it when cells changed order, and captions no longer show their short wording for a moment.
- A long game name on a wide Game cell keeps more of the name: its cut caption is never swapped for a longer wording.

## 2.4.4 (2026-11-09)

- Themes: 107 to pick from, in ten colour families, each with a palette of its own. A theme that is no longer there opens as the nearest one.
- Settings > Look is new:
  - A live preview of your own window in the theme under the pointer, beside a list of every theme by colour. The dropdown above it jumps to a colour.
  - Saved: keep looks of your own and come back to them. Save stores the current look, a double-click on a name renames it, and its x deletes it after asking.
  - The accent has its own box beside Mono, Accent and Spectrum.
  - Under Spectrum, a palette dropdown (the theme's own first, then every palette by colour) and a row for each category. A colour opens its editor over the rows. Once a category has a colour of your own, the palette shows as Custom, and Save keeps it.
  - Cells: corners and outline strength are sliders.
  - Popups: Cells, the default, draws them like the cells; View draws them like the view, with its background and fades.
- Themes reach every window: Settings, Saves, the cell popup, Game sessions, Warning history, confirms, menus and the edit panel take the theme's colours instead of plain grey, the week days included. Classic looks as before.
- OLED: popups, menus and panels stand out again on its black. Their greys start from a near-black instead of pure black, while the view stays true black.
- Classic and OLED have a white accent instead of blue, and so does the Muted palette. A Classic or OLED look still on the old blue switches to white; an accent you picked yourself stays.
- The charts in Game sessions and Warning history follow the colour setting: Spectrum draws them in the game's colour (a cell's own in Warning history), Accent in the accent, and Mono keeps them grey. Warnings stay yellow and red.
- A day's title held at the top of Game sessions or Warning history fades into the list under it instead of cutting it with a line.
- Edit mode:
  - The selection, outlines and guides follow the accent colour instead of a fixed blue.
  - Width and Height have arrows, always shown, as in Settings. Width steps through the widths that can be drawn there, Height by a quarter.
  - A typed size that had to change flashes, so the change shows.
  - Turning edit mode on moves nothing: the title bar keeps its height and the category names stay where they are.
  - A width chip that can't be drawn there is greyed out, and a typed width under the smallest goes to the smallest that fits. Width of all shows the width a tile is drawn at.
  - Categories side by side on a line get room for the same tiles per row, so they draw alike.
  - A swap that Automatic can't draw makes the view your own, so the two trade places as marked.
  - Undo and redo bring back exactly the size and place everything had.
- Readings that come and go: a reading HWiNFO isn't sharing right now shows "not available now", and in edit mode says why. Re-link shows only when a reading is really gone: another PC's layout, a replaced drive or GPU, a renamed reading.
- Game sessions: Compare has its own button beside Pick. Click a session for A and another for B (a click again lets one go), swap them in the bar, then Compare. Back from the comparison keeps A and B. It replaces the Compare in Pick's bar.
- Game sessions and Warning history: the chart's window no longer filters the list under it unless Filter list is on. The table beside the chart still follows the window, and as it moves, its games and cells grow in, fold away and glide to their places.
- The 12V-2x6 connector's pins are drawn in the tile's colour.
- Smoother everywhere: Grid edits glide, a removed cell fades where it was, Storage's groups fold, the edit panel's choices slide, a colour's tones fold open, the cell popup keeps its line while a range loads, and more.
- Fixes:
  - A choice in Settings or the edit panel no longer flashes when picked: the sliding highlight is the only one, and the labels fade over with it. Yellow and Yellow + Red no longer draw a coloured edge under them.
  - Graphs no longer blink when their colour changes (a theme, the colour setting, a cell turning yellow or red).
  - Edit mode: chips and column widths, Alt+arrows, drops before New row, a row's own Fill, and typing kept when the catalog changes.
  - Smaller fixes to the toast's Undo, the update notes and Settings.

## 2.4.3 (2026-11-08)

- Side by side in a column: Beside above on a category stacked under another puts it next to that one, both still in their column, up to four on a line. Press it again to put it back under. Where there is no room for them, they stack again.
- Update notes for several updates sit in one pile of equal cards, so the X stays in the same place.
- Settings > Updates: Check now looks for an update right away.
- Fixes:
  - Game sessions: time asleep or restarting no longer counts as play, the table stays when a zoomed window holds no play, and the table can be sorted with the keyboard.
  - Charts: the hover stays inside a zoomed chart and on a day in view, the bar can be moved at the closest zoom, a session's end reads the same minute on its bar and its ticks, 7 days names the date, and the wheel scrolls a popup taller than the window.
  - The cell popup: a zoomed window over a gap shows no average, and the 15 min peak is the real peak.
  - Warnings: a PresentMon warning ends when the game closes, and the dot turns red when a yellow warning goes red.
  - History: nothing is lost when its file is held by another program at the start, and setting the clock back keeps the hour's peak.
  - With HWiNFO not sharing during a game, HW Deck's own frame count still goes into the session.
  - Saves, Settings, Game sessions and Warning history take the focus when they open and give it back when they close.
  - Smaller fixes to the update notes and Game time's hover preview.

## 2.4.2 (2026-11-07)

- Longer graphs: a cell's graph goes from 15 min to 24 h on the left and 7 days, 30 days, 90 days and All on the right. HW Deck keeps an hourly average and peak of every reading for a year (hist-h.bin), starting from the week it already has.
- Zoom into any graph: the wheel zooms, a drag moves along it, a double click shows it whole. A bar under the graph shows where you are; drag it or its ends. The numbers under the graph follow the part shown.
- The same zoom on Game sessions' and Warning history's charts and on each session's own chart; their tables follow it too.
- Play time counts only while the game is the window in front, past sessions included. A session's details show how long it was not in front.
- After an update, a note in the corner shows what is new, one card for each version.
- Apply this look to all copies one category's style to every category of the view.
- Warning history's button shows a dot for new warnings, red when one of them went red.
- Game sessions: sort the games table by any column, and compare two sessions side by side.
- Fixes:
  - Tile graphs move again with Animations on Full (stopped since 2.1.0).
  - Warnings: no false "back to normal" when a game goes to the background, no warning counted twice, and a fan that spins while its curve says stopped counts as off its curve.
  - Saves: a slot that can't be read is set aside instead of saved over, and a failed save no longer reads as saved.
  - History: nothing is lost after a crash or a quick game restart, and a game that ended while Sessions was closed no longer shows as playing.
  - The cell popup: its graph sits in the middle, the dashed average matches the one under it, the cell's note sits on its own line, and switching ranges quickly no longer blanks the graph.
  - Sliding pills (view tabs, graph ranges, periods, Settings) sit exactly on the option picked.
  - Editing: Ctrl+arrows keep a tile's width, Alt+arrows keep the lead cell in place, flipping "Bad when" swaps both lines, and a drag drops where the pointer is.
  - With HWiNFO off at the start, cells say HWiNFO isn't sharing.
  - Smaller fixes in editing, Saves and Settings.
- Faster: less work while hidden or minimized, and fewer layouts on a start, a resize and a scroll.
- Keyboard and screen readers: popups take the focus and give it back, Escape steps back one layer at a time, and icon buttons have names.

## 2.4.1 (2026-11-06)

- The settings panel is redrawn, shorter and with one line of help at most:
  - Its title is the name of what you selected, and a back button goes from a cell to its category and from a category to the view's settings. The pin is gone: Selected in the editing bar keeps the panel open.
  - The view's settings: the outline right under Arrangement, marking the rows that fill; templates named 2 a row, 3 a row and 1 a row; Height is Fit or Fill; one line of counts at the bottom.
  - Grid: one Tables row, Auto, 1, 2 or 3, instead of Arrangement and Tables. It offers no more tables than categories, and changing the count keeps each category in its table.
  - A category: Column width as a % field and % chips, only the widths that fit its row; Its row, Fit or Fill; the four moves always shown, greyed out where they can't go, each with its key; Width of all and Height of all as chips with Auto, and Level to line up its column. Reset Tiles look also gives its tiles their own size back.
  - A cell: one Name field, for all views or only this one; Width and Height chips with Auto and 0.75; First and New row buttons (First replaces the category's Shown first in Tiles, New row is off on a category's first tile); Decimals, with Auto, and Graph as chips; Hold, fade and the other side folded under one line in Lines.
  - Remove from view is now Remove cell (it leaves every view), and the settings show its category after. Remove category and Remove cell show their key, Del.
  - The lists left in the settings (Big reading, Listed first, a fan curve's source) open a menu in the app's own look, like the game history's All Games, with the arrow keys, Enter and Escape.
  - The chips, the fold and the lists tell a screen reader what they are and whether they are on or open.
- The settings stay out while a cell or category is selected: they no longer slide away when the pointer leaves them or keeps working in the view. Esc, a click on empty space, Selected or the X put them away.
- Selected in the editing bar stays lit while something is selected, and switching it off also deselects the cell or category.
- Storage no longer has a pin button: the Storage button in the editing bar opens and closes it.
- A button in the editing bar you click to close its panel no longer looks selected while the pointer is still on it.
- Fill (was Fill the window) is a setting of the view: it no longer makes an automatic Tiles view your own, and Automatic keeps it. A row of yours can still fill on its own. With little room left, Fill no longer makes the view smaller than Fit: the text keeps the size Fit gives it.
- A tile you size yourself is drawn at exactly that width, even in a row that would otherwise spread out to fill the width. Its width in the settings is the width it is drawn at, the field and the chips always agree, a typed 33 or 67 is the third its chip gives, and changing only its height no longer pins its width.
- Undo and redo go back to the view where the change was made and select again what was selected.
- Delete or Backspace with the focus on a settings button no longer removes the selected category or cell.
- Ctrl+Z in a settings field undoes the last change when nothing is typed in it; Tab moves between the settings' fields.
- A Yes/No graph counts a minute with nothing recorded as No: in a popup its line drops to No there, and pointing at it reads No, also in a warning's chart (it showed a gap and --).
- A number in a colour (a warning, the last game session's grey) no longer flashes white when the view is drawn again, for example on a Height switch.

## 2.4.0 (2026-11-05)

- Themes: Settings > Look starts with eight themes to pick from: Classic, OLED, Soft, Warm, Slate, Aurora, Sunset and Neon. Classic is the look of earlier versions; OLED and Soft, before choices under Cards, are themes now.
- Background: a base colour and a soft fade from any edge or corner, each with its own colour, size and strength.
- Cells: their fill colour, how see-through they are, an outline or none, and sharp, normal or round corners.
- Spectrum has a new palette, Match, that takes its colours from the background's fades, so the two always go together.
- Popups, Settings and the side panels take the theme's colours.
- Your look carries over: Standard opens as Classic, OLED and Soft as their themes, with the colours you had.
- Settings no longer turns see-through while you pick a colour.

## 2.3.0 (2026-11-05)

- With Animations on Full, a popup opened by a click grows out of the tile or button you clicked.
- A popup opened over another one: the one underneath steps back, and the view behind is no longer darkened and blurred twice.
- With Animations on Minimal, layout edits slide into place too (a short slide, no fades).
- Moving the pointer from one tile to the next switches the hover preview at once, however slowly you cross the gap between them.
- The side panels slide at the same speed as popups, and colour changes share one timing.

## 2.2.0 (2026-11-05)

- A tile's size in Tiles is now a share of its row, shown as a %, and a height in rows. It stays the same at any window size and text size, and the size settings no longer show pixels or steps of quarters and thirds: a width in % with 25, 33, 50, 67, 75 and 100%, and a height in rows with 0.5, 1, 1.5 and 2. Dragging a tile's corner snaps to those widths, and Ctrl+arrows change the width by 1% (with Shift, to the next of those widths).
- Tiles per row is no longer a category setting. Layouts that used it look as they did: each tile's width becomes its share of the row.
- No tile is drawn narrower than a minimum that fits its name and caption. Where a window is too narrow for that, the tiles in those rows split evenly over fewer per row (four tiles of 25% become two and two) instead of cutting their text.
- A caption that doesn't fit uses shorter words wherever it appears (tiles, Overview rows and Grid), for example "max 51.0 W" or "not shared by HWiNFO". A name that doesn't fit gets slightly smaller text instead of being cut, and names you type are limited to 24 characters.
- A Grid caption a few pixels too long for its cell is now noticed as cut.

## 2.1.2 (2026-11-04)

- A "15 min max" caption that doesn't fit its tile says just "max", for example "max 1,049 RPM", instead of being cut. It is checked only when its text or the tile's size changes.
- HWDeck.exe carries its real version in its file details again (2.1.1's said 2.1.0).

## 2.1.1 (2026-11-04)

- With no game running, Game time has a graph too: the last 24 hours, Yes for each minute a game was on.
- Captions that were cut in a narrow tile fit now: the Bottleneck's last session (its two biggest shares, without "last:" in front), Game time's last session (when it ended) and the 1% low while a game runs (shorter words, the same numbers).

## 2.1.0 (2026-11-04)

- The bottleneck tells a cap far more often. HW Deck now gets the game's frames from Windows every quarter of a second instead of every second, and only the two Present events it uses. Before, the newest frames were often over a second old when it judged, so it couldn't tell, and kept its last answer. Measured with a test game on an RTX 5090: fps caps from 60 to 238 read capped 100% of the time (38 to 94% before), with no answers left unsure (up to 62% before). The cost is 0.15% of one CPU core, and the game's frame times didn't change.
- A capped game with one busy CPU thread reads capped once its fps has held for 30 seconds. Before, a thread at 80% always meant CPU bound.
- In a game whose frames HW Deck can't count (Vulkan, OpenGL, or Accurate game fps off), HWiNFO's fps sitting at the screen's refresh rate reads as capped (vsync). Its caption says only vsync caps can be seen there.
- The game cells say more: FPS its average this session, 1% low how far under the fps it sits and its lowest of 15 minutes, Bottleneck its split with the most first ("CPU 87%, GPU 10%, capped 3%").
- The bottleneck's description is rewritten in plain words.
- With no game running, the game cells show your last session in a softer grey: its average fps and 1% low with each minute as the graph, how long it lasted and when it ended, and what limited it with each minute as the strip. "last session" sits in each tile's corner, and Game time's corner says how long you played in the last 24 hours. Before, they showed "--" with nothing under it, and Bottleneck showed the desktop's "FPS capped" next to "no game running".
- The bottleneck is a graph now, like the other cells: a line that steps between GPU bound, CPU bound and capped, in its tile, row and table, with the three names along its side in the hover and the popup. A game session's details draw what limited it the same way.
- The dot for unsaved changes sits on the Save button now, not on Saves.
- Tiles: a row of normal-size tiles that leaves room at its end shares it out, so seven tiles four to a row read four over three, all the width. Tiles you sized yourself stay as you set them, and a category of a single row stays as it is.
- Tile sizes in thirds: 1/3, 2/3, 4/3 and 5/3 sit under the quarter steps, so three tiles of 4/3 fill a row of four.
- Calmer during games now also covers a session you start yourself: Full animations switch to Minimal while it records.
- When a game ends, the game cells wait a moment for its summary, so the session before it never flashes in between.
- Smoother motion:
  - A game coming to the front or leaving it no longer rebuilds the whole view: what moves settles in place.
  - A warning's glow is a layer that fades, so the tile isn't painted again every frame. While a game is in front it is shorter.
  - With a popup open, the view under it holds still.
  - A game cell switching between the game and its last session fades once, with no digits rolling from one number to the other.
  - Buttons fade their hover colours.
  - Tooltips show at once right after another one.
  - A new toast message bumps.
  - The HWiNFO banner comes in as one change.
  - The "now" marker under a cell's lines glides.
  - A graph's line turns yellow or red with its text.
  - The popup's hover guide moves at the same speed on any screen.
  - Off has no press scale or tile lift left, and Windows' reduce motion counts from the first frame.
  - Changing Animations or Calmer during games settles the view in place instead of rebuilding it, so the switch moves at once.
  - Back from the tray or the taskbar, the view shows where things are now at once, without rolling digits or sliding graphs from minutes before.
  - A tile you resize glides to its new size, as the tiles around it do.
  - The bottleneck's graph steps from one call to the next instead of sliding through the one between.
  - A button's dot fades in and out.
  - A popup that an extras build opens holds the view still too.
  - A session you record shows in Game sessions without a red wash, and its dot holds still.
- Lighter on the PC:
  - The game check every 3 seconds reads only the process ids, not every process and thread.
  - Game folders are looked for again hourly, or when a new program comes to the front, not every 10 minutes.
  - The history writes only what is new every 15 minutes, to hist.jrn, and writes hist.bin whole once a day and at exit. Before, it rewrote hist.bin every 15 minutes, about 18 MB an hour on a big layout. It keeps the same safety: after a crash, the journal comes back too.
  - Graphs are drawn again only when a pixel would change, and a past session's graph is drawn once.
  - The page lays itself out once a second instead of twice.
  - Back from the tray, only the missed seconds are sent.
  - pace.log stays open while a game is counted, and past 20 MB it becomes pace.log.old.
  - Where HWiNFO runs from is checked on its own process once a minute, not with a list of every process and thread.
  - The frame count's quarter-second timer sleeps while no game is in front, and counting a game's frames no longer makes new lists every second.
  - The popup's and the hover's graphs keep their size instead of measuring the page every second.
- Editing: the settings open on the other half of the window from what you click. With half or more of it on the left, they open on the right, and the other way round. Before, a cell on the right half moved them only if they would have covered it. Settings you pinned or moved yourself, or Storage open, still decide as before.
- Game sessions from before 2.0.1 have their bottleneck worked out again, once, the first time 2.1 starts. They called it "FPS capped" whenever the GPU was under 85% and no CPU thread was busy, and they didn't keep the pace of the frames that 2.0.1 goes by. They did keep each minute's average fps: minutes where it held at one value, or at a cap the same game showed in another session, stay capped, and the rest counts as CPU bound. A note says how many sessions changed, once. The log as it was stays beside it (games.log.before-2.1).
- The window keeps its size when you un-maximize it or bring it back from the taskbar. Before, it grew by the height of a title bar each time.

## 2.0.2 (2026-11-03)

- The bins: the delete button says "Delete permanently", in its hover text, the question it asks and the note after.
- Editing: the settings stay open when they slide across to the other side. They went away once past the pointer, as if it had been in them and left (after moving the selected category to the other side and clicking it again).

## 2.0.1 (2026-11-03)

- The bottleneck tells an fps cap from the CPU by the pace of the game's frames. "FPS capped" now needs the frames to come at a steady pace. With the GPU under 85% and the pace going up and down, it says CPU bound. Before, an uncapped game whose busiest CPU thread stayed under 80% read "FPS capped" most of the time. It needs Accurate game fps (Settings). Without it, or in a Vulkan or OpenGL game, it can't see a cap, so a capped game reads CPU bound.
- The bins: every row has a button to delete it permanently. It asks first, and there is no undo.

## 2.0.0 (2026-11-02)

- Look, in Settings: the cards (Standard, OLED: true black with the cards drawn as lines, Soft: no lines, a shadow) and the colour (Mono, Accent: one colour on the tabs, periods and switches, Spectrum: a colour for each category on its name, icons and graphs, and the accent). Nine palettes to start from, and any colour of your own for the accent or a category: a grid of tones, a hex, or the full picker. Spectrum's colours carry to the cell popup, the hover preview, game sessions and the warning history. While you pick, Settings turns see-through for a moment so you see the change on the view.
- Warning history, redone like game sessions: the last 7 days at a glance, a period and a cell to look at, a bar a day split yellow and red, each cell's share, and a row per cell and day that opens to each crossing and a chart of the reading around it.
- Bins for game sessions and warnings: Select picks rows (or Pick all) to move to the bin, and the bin icon shows what is in it, to bring back. What Keep sets aside goes there too. Undo takes a move back. Keep sessions and Keep warnings can be Forever, now the default.
- Starter: a first layout built from this PC's sensors for a new user. Someone with a layout of their own gets a note, and Starter stays in Saves to load.
- The title bar: Save beside Saves, undo and redo always there, and while editing a strip of its own (Category, Storage, Selected, undo, redo, Done). Storage and the cell settings can move to either side; pinned, they stay open.
- Game sessions: start one of your own with the play button (it asks first), with a recording strip to rename it and stop it. Sessions open shut, and the one you open scrolls to the middle.
- Every hover text is HW Deck's own tip. Tab no longer walks the buttons, and there are no focus rings.
- Folding a category is gone. Switches slide. The texts across the app were rewritten.
- Motion: Storage and the cell settings slide in from the side they open on, and across when they swap sides. Categories and cells glide to their new places after a move, an undo or a redo. Settings' choices slide, rows going to or from a bin slide, and the session you open glides to the middle. Minimal and Off turn it down as before.
- Narrow windows: editing keeps the window's own buttons on screen, and the session and warning rows keep their names.

## 1.5.11 (2026-10-31)

- The 12V-2x6 connector's pin bars, and the pins in its popup, turned yellow at 9.2 A and red at 9.5 A whatever lines you gave the cell. They now follow the cell's own lines, like the cell itself and the warning history.

## 1.5.10 (2026-10-27)

- The window keeps its size and place when that place is on a screen that isn't there as HW Deck starts (a TV that is off, a monitor unplugged). It opened at its default size, and the next save put that size over yours. It now opens at your size on the screen you're on, keeps your place, and goes back there once that screen is on again, unless you moved it in the meantime. The same goes for a screen that goes away while HW Deck runs.

## 1.5.9 (2026-10-26)

- The spinning fan icons in Overview's rows turned around a point just below their middle, so they wobbled. They now turn in place.

## 1.5.8 (2026-10-25)

- A restart of HWiNFO (Restart HWiNFO, or Keep HWiNFO sharing's task) no longer bothers you: HWiNFO comes back in the tray and its window never opens. It could come back as a window on the taskbar, or open, and take the focus. The restart now sets HWiNFO to start minimized, Sensors-only and without its welcome screen, with its close button minimizing to the tray. If HWiNFO takes the focus as it starts, it goes back to the window you were in. Keep HWiNFO sharing also waits until you haven't touched the keyboard or mouse for 2 minutes (until HWiNFO has run 11 h 40 min at most, as for a game). Turn it off and on once to update its task.

## 1.5.7 (2026-10-25)

- Keep HWiNFO sharing: a task turned on with 1.5.0 kept that version's script, which counted HWiNFO's run time in local time, so the night the clocks go back it could restart HWiNFO an hour late, after the free version's 12 hours. Settings now says to turn it off and on once, which updates it.

## 1.5.6 (2026-10-23)

- After a graphics driver update (or a driver reset) the window could stay slow, a few frames a second, until HW Deck was started again. It now starts itself again 30 seconds later, and waits while a game or another full-screen app is in front.

## 1.5.5 (2026-10-19)

- A click anywhere on the 12V-2x6 connector cell opens it, its pin bars too (they didn't).

## 1.5.4 (2026-10-18)

- Settings, Same game again: how long a game can be closed and still carry on its session when you start it again. 30 minutes unless you change it (it was a fixed 5); 0 makes every start a new session.
- Settings are grouped: Window, Startup, HWiNFO, Games, Data, Keys and About, each in its own block.

## 1.5.3 (2026-10-17)

- Yes/No readings (throttling flags and the like) show as Yes or No everywhere: their HWiNFO average as a share of Yes (it showed "0% yes" or "1% yes"), their lines in Grid, the popup and its graph, game session reports and the warning history (they showed "1 Yes/No"). Lines added to a Yes/No cell start where they warn on Yes (they started where a Yes/No reading never gets, so it never warned; such lines saved by an older version are moved there, without marking a saved slot as changed), and lines added to a usage (%) cell stay within 100%. Lines suggested for "bad when below" are never put under zero on a reading that doesn't go there (they are left for you to type), and Intel's Distance to TjMAX gets lines for when it gets low (it was offered the high-temperature ones, which never warn); a game session's "hottest" no longer picks it, renamed or not.
- A reading a hair below zero shows 0, not -0.
- A HWiNFO reading that turns infinite for a moment no longer stops every value on the page for the rest of a game session, and the session still gets its line (a session an older version saved with one too).
- The clock set back (a time sync) no longer cuts, splits or drops a game session or one of your own, and no longer stretches a warning's hold: they go on with the time they ran. Quitting right after still saves the history, and a minute's graph point isn't written over by the seconds lived again. A session HW Deck finds ahead of the clock when it starts is logged at its own times.
- Game session files: one that a backup or sync tool holds as HW Deck starts is read once it is free (HW Deck saves beside it meanwhile, in games.current.2.json or games.custom.2.json), so the session it kept isn't lost; a session is never logged twice, even when its file couldn't be deleted; a session line games.log refuses (another program holds it) is kept in games.log.pending until it goes in, so a quit or a crash meanwhile doesn't lose it (that file held too is read once free); a game closed just as Windows reuses its process id ends on time; a session written just before a power loss no longer takes the next session's line with it.
- settings.json held by another program as HW Deck starts is read again every 5 seconds, with what you changed meanwhile kept (the run used to stay on defaults: Accurate game fps and update checks off until a restart).
- Game session reports keep voltages and currents at their own decimals (they kept one), and colour a peak by the lines it really passed.
- Now playing stays at the top of the sessions popup when a merged session's earlier line couldn't be taken out of games.log at once (it is tried again), and the open popup updates when a line that had to wait goes in. Clear and Delete also take out what was waiting to go in for those sessions, and a session file read later doesn't bring them back.
- Smaller fixes: a click on a category's or cell's settings right after typing its name or a size there now does what it says (the typed value went in and the click was lost); Ctrl+arrows in a tile's size field apply the size typed there first, and typing right after Ctrl+arrows is no longer wiped; a list in the cell or category settings used with the keyboard keeps the focus (as do its buttons after Space or Enter), Ctrl+Z and Escape work there, and one opened with the mouse lets go once a key for the page comes (1 2 3, E, Delete); a double-click on a remove button (a category's x, Remove from view, Remove category, a curve point's x) or a reading's x in Customize, a Hide in Storage, or on a button or a backdrop that closes its popup (a slot's Load, a question's answer) does one thing, and its second press doesn't land on what was under it (the same for any button in a cell's or category's settings); with Animations off, the popup graph's hover line follows the pointer without gliding; a tap on the title bar or a window edge on a touch screen no longer leaves the window stuck to the pointer; the sessions popup opens any session from the keyboard (Enter or Space), and Customize picks the category whose name you reach with Tab.

## 1.5.2 (2026-10-16)

- A layout or setting that couldn't be saved because another program had the file open is saved again every few seconds until it goes in (it used to wait for your next change, and a quit lost it).
- The quick graph you see when you hover a Yes/No cell shows a short Yes as Yes, as its full graph does.
- Undo after Ctrl+arrows and a setting changed right away goes back through them in order.

## 1.5.1 (2026-10-16)

- Game sessions: the sessions popup shows the game you are playing at the top, "now playing", with its full report updating live. A session now ends 5 seconds after the game closes (was 30), and starting the same game again within 5 minutes carries on that session: the break shows in its chart and doesn't count as play, in its length, the week's numbers or Game time. The browser demo shows both.
- A view file another program holds, or one that can't be read: HW Deck no longer resets the view every few seconds while it waits. When it sets an unreadable view aside after 2 minutes, it saves the view you see right away, and files set aside together are named in one note. A save made just before a held view comes in no longer goes over it.
- Ending HW Deck from Task Manager while starting it again no longer leaves none running.
- After a second with no reading, a warning's hold starts again in the warning history too, as on its cell.
- Ctrl+arrows in a tile's size field keep the focus in the field. Moving a category right after Ctrl+arrows keeps the two steps in order for Undo.
- Customize's drag handles work on a touch screen.
- The sessions popup's week numbers count the same 7 days as its bars, and a session's chart puts its clock marks on round times in your own time zone.
- When Windows doesn't let your account count game frames, Accurate game fps says how to ask again.
- An update no longer turns Start with Windows back on because another copy of HW Deck has it on.
- A fan curve point dragged near the top of its chart no longer runs away to huge speeds.
- Maximized, the window's edges no longer show resize arrows or swallow a click: the top edge drags the window like the title bar.
- A 12V-2x6 connector cell with its lines set to None still puts uneven pins in the warning history, as its tile shows them.
- Smaller fixes: a slot another program held at the start comes in once it is free, even while the view is still held, and a file that can be read again is never set aside as damaged; Grid's cells can be dragged on a touch screen in edit mode; a Customize drag whose list changed under it no longer drops the row at the end; a cell removed and brought back starts its warning fresh, as the warning history does; the 12V-2x6 connector's pin warning follows the warning history while its pin readings are gone; a reading added in the middle of a second no longer ends or starts a warning a second early; a tile let go where it was is marked selected; a second finger on a touch screen no longer takes over a drag, a size handle, a fan curve point or a Customize row; a cell added or re-linked lets a selected category go, so a second Delete doesn't remove the category; warnings keep counting while you drag, and for cells you can't see, and a line half typed no longer turns a cell yellow; the settings drawer stays open while you drag a fan curve point, and Escape puts the point back; turning a cell's lines off ends its warning on the page too, as in the warning history; a cell's colour is judged once a second with that second's values, as the warning history does, so a redraw, a game coming to the front or a cell brought back with Undo no longer shows a warning the history never had; Escape on a curve point leaves Undo and Redo as they were; the browser demo fills in the minutes a background tab missed; a name being typed in Customize stays when the readings list changes; Keep HWiNFO sharing counts HWiNFO's hours right across a clock change (turn it off and on once to update its task); a click on a cell or a category right after typing a size or a name selects it; a cell drawn first in its category, dragged further down it, lands where the mark showed; a game coming to the front no longer redraws the view under a cell or handle you are holding; pressing E while holding a cell lets go of it instead of moving it after edit mode is off; clicking the "Bad when above" or "below" already picked no longer moves a cell's lines past its reading (it stopped warning); clicking "All fit", "Fill the window" or the table count already picked changes nothing; Escape on a cell you are holding lets go of it without selecting it; the drop mark in a category with a cell shown first marks where the cell really lands.

## 1.5.0 (2026-10-16)

- Keep HWiNFO sharing: HWiNFO comes back by itself after the task restarts it. Its welcome screen used to wait for a click, sharing nothing. The task now turns that screen off and starts HWiNFO in Sensors-only mode.
- Keep HWiNFO sharing says under its switch when the task couldn't do its job (HWiNFO moved out of Program Files, no admin rights, a signature that didn't check out).
- Game framerate shows nothing instead of 0 for games HW Deck can't count (Vulkan, OpenGL, DirectX 9) and for the first seconds after you switch back to a game. Their sessions keep HWiNFO's fps.
- Alt-tabbing out of a game no longer shows its background frame cap as its fps for a few seconds, or logs fps warnings for it.
- Update now (from this version on) says how it went once HW Deck is back: updated, cancelled, or why it didn't install. It reopens the same copy, and never installs an older version.
- Lines on a Game time cell turn it yellow and red, like any cell.
- Start with Windows shows off when Task Manager has HW Deck turned off at startup. Turning it on in HW Deck, or a new install with it ticked, turns it back on there too.
- Apps that run in the background all day from Steam (Bongo Cat, VTube Studio, OBS, Blender and the like) no longer count as a game: a session starts only with a game in front. Neither do launchers, browsers and media apps added to Steam (Battle.net, EA app, GOG Galaxy, Playnite, Chrome), nor Windows' own programs when one of them is added to Steam (cmd, PowerShell, the on-screen keyboard): Task Manager or Calculator in front no longer starts a session that lasts all day. Games added to Steam through one emulator go by the emulator's name, not by the first game's.
- A reading hovering on its line no longer flashes its cell back to white and replays the glow every second. Past its line, waiting out its hold time, a cell keeps its amber edge instead of going plain.
- A game that closes no longer has the half minute after it counted as play: a game that ran under a minute isn't listed, a session's averages leave out the idle PC after the game, and Game time stops when the game does.
- The installer keeps what you tick or untick for Start with Windows and the desktop shortcut, on a new install and on an upgrade.
- Graphs of readings that sit at or near 0 most of the time (a drive's rate, a fan stopped at idle) show their bursts again instead of cutting them off.
- Smaller fixes: Game time no longer counts a sleep for a second after the PC wakes; the demo has Game time; two Windows accounts on one PC no longer stop each other's Accurate game fps or take over each other's Keep task; the Keep task (it runs as admin) keeps its script where only admins can write and starts clean of the user's settings that could load code into it; starting HW Deck while a copy runs as admin no longer crashes; a failed export says so; a window shown from the tray comes back on a screen that's still there; Settings no longer loses what you're typing when it updates; a failed update deletes its download, and an antivirus checking the new installer no longer stops it; a view file another program had open as HW Deck started (a sync tool, an antivirus) is no longer set aside as damaged, and if it's still held when the page starts, HW Deck says so, saves nothing over it and shows it once it's free (a slot held the same way says so when you save to it); the window's place and the log lines are written safely; HW Deck stops reopening its page after it closed three times in a few minutes, and says so; a session picked up again after a restart no longer counts its first part twice; a quick look at another game right after a switch no longer moves the session again; Automatic Grid shows one table or two by which gives the bigger text, the same every time for a window (it used to depend on the view before it, and could flip on a resize); a days value typed in Settings is kept when Settings redraws; the toast's Undo no longer undoes a newer change; the warning history shows peaks below 0; searching "GB" finds memory readings; the browser demo no longer opens calmed, and its Game time has no made-up min and max; quitting while HWiNFO wasn't sharing (or with no game running) no longer puts an old value in the graphs; ticking a box in a cell's settings takes one undo step, not two; moving a category with Alt+arrows stays one undo step in a long session; Customize in the sessions popup puts a name back when you clear it, and doesn't mark the layout changed when nothing changed; Grid's Tables Two and Three give that many tables, also when the last category is the big one; Ctrl+S takes a name or size you're still typing, and a tile resize you just made with Ctrl+arrows; after saving into another slot, Undo no longer links the view back to the slot you left; importing into a filled slot asks first, and Undo can't make the view that slot again; Show older in the warning history keeps open groups open; a cell with lines and a fan curve logs the right peak; after its page's browser stops, a minimized HW Deck comes back in the tray instead of open; uninstalling also removes Start with Windows when it was turned on in Settings. HW Deck no longer grabs the focus for a moment when it starts in the tray, or when a monitor's scale changes behind a game (a TV turned on). Accurate game fps turned off and on again before signing out still works after the next sign-in; Restart HWiNFO finds a portable HWiNFO in a folder with an apostrophe in its name; a 1 px Ctrl+arrow step on a big tile is kept, and so is the other side when you change one; a wide tile in a one-per-row category stays wide when you make it wider; a cell turns yellow or red in the same second as its warning in the log; in the browser demo, a reading added from Storage has its last 15 minutes at once. The 12V-2x6 connector's pin warning stays on while a pin hovers around 1.5x its share, as in the log; one unreadable Steam or Epic game file no longer hides the games listed after it; a recording's name cleared and left comes back; after emptying a slot, Undo can't make the view that slot again. Ending HW Deck from Task Manager after closing it to the tray once quits it cleanly instead of hiding it; a view or slot file that stays unreadable (a bad sector, permissions from another install) is set aside after 2 minutes instead of blocking every save; saving into a slot another program has open (a sync or a backup tool) waits for it instead of picking another slot or linking the view to it; dragging a row in Customize keeps a name you were typing; a cell's warning follows the log around a HWiNFO stall; a GOG DLC no longer renames its game, and Steam rewriting its library list no longer drops games for 10 minutes; edit mode sizes the text with hidden titles as the normal view does; unticking Start with Windows in the installer also removes one turned on in Settings, and uninstalling removes it from a folder with an apostrophe too.

## 1.4.8 (2026-10-15)

- Update now: when a new version is out, the button in Settings downloads it, checks it, installs it and opens HW Deck again (Windows asks for permission once). It used to open the releases page. Works from this version on, for HW Deck installed with the installer.

## 1.4.7 (2026-10-15)

- Releases come as the installer only: the zip is gone. Install or update with the PowerShell line in the README, or run the installer.
- Game time, under HW Deck in Storage: how long the game you are playing has run (1h 05m), with its name under it. With no game it shows --.

## 1.4.6 (2026-10-15)

- Accurate game fps, in Settings (off by default). HWiNFO's fps can be another app's, a browser, Discord or a game's own launcher: HWiNFO reports whichever app makes the most frames. With this on, HW Deck counts the game's own frames, so sessions and the new Game framerate readings are right. Windows asks for permission once (it adds your account to Performance Log Users), then you sign out and back in. DirectX games; others keep HWiNFO's fps. Turning it off, or uninstalling, takes the permission back.

## 1.4.5 (2026-10-14)

- Dragging a cell no longer opens its settings (or, outside edit mode, its popup). A click still does.
- The new version check runs as soon as HW Deck starts, instead of 30 seconds later, or the next day when it had checked that day already.

## 1.4.4 (2026-10-14)

- The first-run screen, the red banner and the README say exactly where HWiNFO's sharing is switched on: Config, Main Settings, General / User Interface, Shared Memory Support.
- New in Settings: Keep HWiNFO sharing, off by default. A Windows task restarts HWiNFO (installed in Program Files) after about 11 hours, with sharing on, so the free version never hits its 12-hour limit. Turning it off deletes the task, and so does uninstalling HW Deck or deleting its folder.

## 1.4.3 (2026-10-13)

- Graphs scale better. A far spike (a second at 1,700 fps) no longer squashes the line: it's cut at the top with its value next to it. Readings that can't go below zero start at 0. And a small change stays small: a temperature graph spans at least 10 degrees.
- Each cell can set how early it fades toward its lines ("Fade in" in its Lines, in its own unit, 0 for none). Past yellow it now fades toward red too.
- Full animations switch to Minimal while a game is in front, and back after, to leave the CPU to the game. "Calmer during games" in Settings turns it off.

## 1.4.2 (2026-10-13)

- Full animations use about a third less CPU: a graph only slides when the move is big enough to see.
- Reduced is gone. It moved everything 10 times a second and looked choppy. Full costs less now, and Minimal keeps everything still. If you had Reduced, you get Full.

## 1.4.1 (2026-10-13)

- Memory shows in GB, with how much of it is in use ("34% of 64 GB"). Its lines are typed in GB too.
- Hide a reading or a whole sensor from Storage with the eye on its row. The Hidden chip brings it back.
- Storage hides an integrated GPU next to a discrete one, and readings that have only ever been 0, like empty fan headers (not a GPU's fans or error counts). They're under Hidden too.
- Animations draw at most 30 frames a second (10 in Reduced), so HW Deck uses far less CPU and GPU while it's on screen. Fans out of sight stop turning.
- The sessions and warnings popups open faster with long logs and free their memory when they close.
- Fixed: a session kept running while the PC slept, so a forgotten one counted the night.
- Fixed: a reading hovering on its line logged OK and YELLOW over and over, and its cell kept going back to normal.
- Fixed: one uneven 12V-2x6 connector could log the same warning twice.
- Fixed: a layout exported from the demo couldn't be imported in the app, and the other way round.
- Fixed: maximized, the window covered an auto-hide taskbar so it couldn't come up.
- Fixed: Keep sessions only applied to the list the next day.
- Fixed: a damaged settings file could later cut sessions and warnings down to 30 days. Now it's kept aside and nothing is cut until you set the days again.
- Fixed: a power cut or a crash at the wrong moment could empty a log or lose the session in progress. Files are written safely now, and the PC going to sleep saves everything first.
- Fixed: a line that warns below (a pump too slow) showed the mildest value as the peak in the warning history.
- Fixed: a warning whose reading went away (a drive unplugged) stayed ongoing until HW Deck quit.
- Fixed: the timeline of a session over 16 hours had its times on top of each other.
- Smaller fixes: Customize no longer redraws the whole dashboard, restoring the window no longer rebuilds it, the cell popup's longer graphs no longer redraw every minute, and Restart HWiNFO checks its maker's exact name before running it as admin.

## 1.4.0 (2026-10-12)

- Try it in your browser at rodrigoarsenioo.github.io/hwdeck, with made-up readings.
- Game sessions have a new layout: a summary on top, a chart of the fps and what limited it, and your readings in three columns with their yellow and red lines.
- Customize what a session shows: add, rename, hide or reorder categories, and put any reading in them.
- Record sessions of your own with Start session, for a benchmark or a render. Several can run at once, even next to a game.
- Delete a single session.
- Choose in Settings how many days sessions and warnings are kept (30 by default).
- The bottleneck is grey instead of coloured, and it works with no game running too.
- Fan curves: no PREDICTED tag and no tolerance band. Points stay sorted, so two at the same temperature make a step.
- Fixed: a fast click outside a popup didn't close it.
- Fixed: a click on a cell right after the window opened could be lost.
- Fixed: maximizing hid a few pixels at the top of the window.
- Fixed: on start, the dashboard showed placeholders for a moment and then jumped.
- Fixed: Enter in the days fields cancelled the question it opened.

## 1.3.0 (2026-10-12)

- Tiles can be any size, from a quarter of a tile to two tiles each way. Drag a tile's corner (it snaps to quarter steps, to the edges of other tiles and to the bottom of the column beside it; hold Alt for any size), type the size in tiles or pixels, or use Ctrl+arrows.
- Quick sizes in a tile's settings: its width and its height in quarter steps, from 0.25 to 2 (1 by 0.75 is two clicks).
- A tile can start a new row: it and the tiles after it go under the ones before it, so a row can end early.
- Give all of a category's tiles one size at once, or press Fit the row to make its column end level with the one beside it.
- Small tiles show what fits: first the graph goes, then the caption, and the smallest show just the value.
- One tile high is the same in every category, even where the tiles hold less (no caption or graph).
- A tall tile at the bottom of a category is really two tiles tall now.
- Lines on both sides: a cell can warn above one value and below another, like a pump that runs too slow or too fast.
- In Grid, game readings (fps, frame times) show this game session's min, average and max instead of HWiNFO's own.
- GPUs that report their 12V-2x6 pins get a connector cell: each pin's current, with a warning when one pin carries too much.
- Edit mode no longer runs past the bottom of the window, and the view leaves the same room at the bottom as at the sides.
- The fans count in Overview includes predicted fans, and Yes/No readings no longer warm toward yellow.
- Game sessions: the fps chart is three times taller, with a scale, fps and 1% low as their own lines, and a read-out for the minute you point at. "Limited by" shows how each minute split between GPU bound, CPU bound and capped, so it matches the percentages, each in its own colour.
- The bottleneck's popup has the ranges the other readings have (1 hour to 7 days), kept across restarts.
- A fan tracked against a curve can stay quiet when it's off it: untick "Warn when it is off the curve" and it only says how far off it is.
- The automatic arrangement puts the categories in balanced columns, as many as the window has room for.
- In Overview, the light on the row under the pointer leaves room around its icon and text.

## 1.2.0 (2026-10-11)

- Arrange each view your own way: drop a category on the edge of another to put them side by side or stack them, or start from 2 columns, 3 columns or one per row. A view stays automatic until you change it.
- Column widths follow what each column holds, so columns end about together and tiles line up. Drag the line between two columns to set them yourself.
- Looks per category and view: tiles per row, short tiles, a hidden title, the reading shown first; in Overview a card, a small card, a list or a band.
- Tiles can be wide, tall or big, and a cell can have its own name in each view.
- Fill the window: when there's room left, tiles grow taller to use it. Spacing (tight, normal, roomy) changes every gap.
- Long Overview cards split into columns and Grid spreads a long category over both tables, so more fits on screen.
- Edit mode shows the view at its real size: Storage and the settings slide in from the edges.
- The title bar shows this PC's name (or a title you pick) and the time. Restart HWiNFO sits next to the views.
- The window always opens inside the screen, and switching views is quicker.
- Switching views fast no longer freezes the window for a few seconds.

## 1.1.0 (2026-10-11)

- An installer (HWDeck-1.1.0.msi): Start menu shortcut, an optional desktop shortcut and Start with Windows, a new version installs over the old one, repair and uninstall from Windows settings. The zip stays for a copy you keep in a folder.
- Bottleneck: a new cell (under HW Deck in the list) that says what limits your fps while a game runs: the GPU, the CPU, or an fps cap.
- Game sessions got a new look: a table with fps, 1% low and what limited the game, and per session the main readings against their lines plus fps minute by minute.
- Tells you when a new version is out. It asks GitHub once a day; you can turn that off in Settings.
- Warnings cut short by quitting, sleep or HWiNFO stopping now keep their real peak.
- Going to sleep ends open warnings instead of counting the sleep as part of them.
- A frozen HWiNFO feed can't set off warnings anymore.
- A locked or damaged history file is kept aside instead of being overwritten.
- Fixes around shutdown, logoff and restarting; the window remembers it was maximized.
- Small UI fixes: search bar spacing, "Yellow + Red", single graph points show up.

## 1.0.0 (2026-10-11)

First release.
