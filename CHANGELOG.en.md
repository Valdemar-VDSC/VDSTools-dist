# Changelog

*[Version française : [CHANGELOG.md](CHANGELOG.md)]*

## 1.8.5 — December 24, 2026

**The tree sidebar, `NativeTreeSidebar`: three requests from a customer. And macOS 26 symbols:
gradients and gauges.** No signature changes. Only one behaviour does, and only if you use
`ShouldRefuseMove`.

**Read this before updating.**

- **`NativeTreeSidebar.ShouldRefuseMove` may be called for one more place.** When you refuse a place
  inside a collapsed folder, or at the end of an expanded one, the tree now asks you about the place
  just after that folder. Return `True` if you do not want that one either.

**New.**

- **A place between two collapsed folders.** Folders that may only be reordered among themselves can
  now be dropped between two collapsed folders, wherever the pointer is. On its own, AppKit only
  offers that place when the pointer is far to the left.
- **`ArrowAtEdge(item, toRight)`** on `NativeTreeSidebar`: the → or ← key has nothing to do on the
  selected item. Return `True` when you handle it, for example by moving the keyboard to the next
  pane, as Finder's columns do.
- **`ShouldRefusePickUp(item)`** on `NativeTreeSidebar` and `NativeSidebar`: a fixed item, such as a
  bin, can no longer be picked up.

The demo's folder tree window shows the first two.

- **Gradient symbols, on macOS 26.** `NativeImageView.SymbolGradient` for an image, `GradientIcons`
  for the coloured icons of the three sidebars. The colour is still yours.
- **Gauges that draw continuously, on macOS 26.** `NativeImageView.SymbolVariableMode` chooses how a
  symbol's value is shown: the stroke fills up, or the layers light one by one.
- **`NativeSymbolEffect.SetStyle`** sets both on any image view or button, and `StyleAvailable` tells
  whether the system knows them. Before macOS 26, symbols stay flat.

The demo shows them in "Placeable controls (end)" and "Sidebar".

**Fixed.**

- **`NativeColor.Value` and `NativeColor.EffectValue` in dark mode.** Called outside a `Paint` event,
  for example in a button's action, they returned the light mode colour. They now follow the
  application's appearance. Inside `Paint`, nothing changes.
- **`NativeLabelControl.AllowsExpansionToolTips` did not show its bubble.** The full text of a
  truncated label now appears on hover, and follows a text changed at run time.
- **`NativeTableView`: a row dragged in dark mode.** The card that follows the mouse could have a
  white background, with light text nobody could read. It now follows the table's appearance, and so
  do the border of `NativeDropView` and the selection of `NativeCollectionView`.

## 1.8.4 — December 21, 2026

**`NativeTableView` repaired in the compiled library, and dozens of AppKit settings Xojo does not
expose.** If you use the 1.8.3 library and `NativeTableView`, please update. No signature changes,
but three behaviours do: read this before updating.

**Read this before updating.**

- **`NativeLabelControl.LineBreakMode` really truncates.** On a Xojo label the value read back, yet
  the text kept wrapping. A label already set to a truncating mode will therefore look different.
- **`NativeColorWell.Value` and `Changed` return the opacity**, which was lost although the colour
  panel shows its slider. For colours that are always opaque, `SupportsAlpha = False` (macOS 14).
- **`NativePrint.Print` returns False for a `DesktopHTMLViewer`**, without printing anything: use
  `PrintSheet` (see below).

**Fixed.**

- **Five `NativeTableView` events reached the wrong handler with the compiled 1.8.3 library**:
  `CreateCellView`, `PrepareCellView`, `CellClicked`, `ColumnClicked` and `ColumnDragged`.
  `CellKinds.Custom` columns stayed empty, and an application run from the IDE crashed when
  displaying them. Reported by a customer. The source edition was not affected, and your code does
  not have to change. The 1.8.3 demo had this defect.
- **`NativePrint.SaveAsPDF` on a `DesktopHTMLViewer`** returned True and a blank page. The web page
  now comes out in full, over several pages. Reported by a customer.

**Tables, text, labels.**

- `NativeTableView.AllowsTypeSelect`: selecting a row by typing its first letters, on by default,
  can be turned off.
- `NativeTextView`: `ShowFindIndicator` (the yellow find bubble), `SetParagraphStyle` (line spacing,
  space after, indents), `ShowCompletions`, `SetCaretColor`, `SetSelectionColors`, `SetLinkStyle`,
  `LinkToolTips` and `GrammarChecking`. As for grammar, the macOS 27 checker flagged none of our
  faulty sentences: do not rely on it.
- `NativeLabelControl.LineBreakStrategy`: no more single word left alone on the last line.

**Windows and sidebar.**

- `NativeWindowStyle`: exclude a window from screenshots and screen sharing (`SetCaptureExcluded`),
  hide or dim a title bar button (`SetStandardButtonHidden`, `SetStandardButtonEnabled`), know
  whether it can really be seen (`IsVisibleOnScreen`, `IsOnActiveSpace`), move it from an area of
  your own (`PerformDrag`), its appearance animation and full-screen sizes.
- `NativeWindowChrome`: the sidebar collapses by itself when the window shrinks, as soon as the
  detail has a minimum width (`SetMinimumWidth`); `SetCollapsesOnWindowResize`,
  `SetCollapseBehavior` and `SetPreferredFraction` adjust the rest.

**Menus, toolbar, menu bar.**

- `NativeMenu`: `SetToolTip`, `SetFont`, `MinimumWidth`, `Cancel` to close an open menu, and
  `MenuBarVisible` to hide the menu bar.
- `NativeToolbar.SetCenteredItems` centres items; `NativeToolbarItem.SetPossibleLabels` reserves the
  width of the longest label, so the toolbar no longer jumps when it changes (macOS 13).
- `NativeStatusItem`: `AllowsRemoval`, `QuitsWhenRemoved`, and `AutosaveName` so that the item finds
  its place again.

**Colours, images, surfaces.**

- **`NativeImageInfo`**, a new class: what an image file says about itself — dimensions,
  orientation, profile, date taken, camera, settings, location — without decoding the image.
- `NativeColor.WithEffect` and `EffectValue`: the pressed, disabled or rollover variants of a
  colour, computed by the system.
- `NativeImageView`: `SetCapInsets` (stretchable image), `DynamicRange` (HDR photos, macOS 14) and
  `ShowResource`.
- `NativeColorWell.DragColor` drags a colour; `NativeDragSource.ReturnsOnCancel` chooses whether the
  thumbnail flies back when the drop is refused.
- `Appearance` on `NativeAlert` and `NativePopover`: light or dark, whatever the window;
  `NativeAlert.WindowHandle`; `NativeVisualEffectView.SetMask` cuts out a free shape.

**Files, Finder, clipboard.**

- `NativeFilePanel`: tags (`SetTags`, `Tags`), hidden extension, name field label, folder creation,
  packages, iCloud options. `ApplyTo`, called after writing, sets the chosen tags on the file: the
  panel does not.
- `NativeWorkspace`: `Recycle` (move to the Trash), `OpenWith`, `DefaultApplication`,
  `ApplicationFor`, the frontmost application (`FrontmostName`, `FrontmostBundleID`), and `Launch`
  (in the background, hidden, as a second instance, with arguments).
- `NativePasteboard`: `WriteFiles` (files the Finder can paste), `Clear`, and, on macOS 15.4,
  `DetectValues` (link, email, phone number, amount…) and `DetectContentType` (the kind of file
  copied, without reading it).

**Ten more traps in the reference**, from the 80th to the 89th: the order of events in a library, printing a web page, the status item that comes back hidden, `defaultParagraphStyle`, the
semantic colour made transparent, the mask made from a 1x image, the item group without a selection,
the window excluded from capture, the sidebar collapse, and the Xojo label that ignores its line
break mode. `SelectedIndex` and `SelectionMode` of `NativeToolbarItemGroup` are documented there as
having no effect. The `MaximumNumberOfLines` entry of `NativeLabelControl` is corrected: the label's
height is what cuts the text.

## 1.8.3 — December 17, 2026

**Seventeen new classes: a complete MapKit map, a PDF viewer, printing, text recognition, split
panes, sheets.** No existing signature changes, but one behaviour does: read this before
updating.

**Read this before updating.**

- **`NativeControlHost.Fill` sets the anchor's "Allow Tab Stop" to False.** This affects every
  anchor and every placeable control: the Xojo anchor stayed in the tab order without ever handing
  focus to the native view, which made an invisible stop on the Tab key. To keep the old
  behaviour, set `AllowTabStop` back to True after `Fill`.
- **The library is built with Xojo 2026r3.1** and works from Xojo 2025r3 to 2026r4. Measured: built
  with 2026r4, it would no longer link in earlier versions. The trade-off: `Picture.Template`
  support (below) is only active in the source edition compiled in Xojo 2026r4.

**The map: `NativeMapView`**, with `NativeMapPin`, `NativeMapPlace` and `NativeMapRoute` (MapKit).

- Region, camera (pitch, heading), zoom range, bounded panning area; standard, hybrid and
  satellite styles, 3D elevation, traffic, points of interest by category, appearance.
- Pins (colour, glyph, image, callout, (i) button, draggable, clustered, priority), circles,
  polylines (dashed, geodesic) and polygons; zoom to show everything or chosen overlays.
- Place search, with completion as you type (`Complete`, `CompletionsReady`); address to
  coordinates and back; driving, walking and cycling directions, with alternatives, picked by
  clicking their line (`OverlayClicked`).
- GeoJSON import (`AddGeoJSON`): polygons with holes and islands, lines, points, and their
  properties. MapKit provides no region or country outlines: a GeoJSON file brings them.
- GPX: import (`AddGPX`), export (`ExportGPX`, `SaveGPX`) that keeps each point's elevation and
  time, and elevation profile (`ElevationProfile`, `DrawElevationProfile`, `PointAlong`), with
  ascent and descent.
- Distance measuring: `Distance`, `PathLength`, `OverlayLength`, `FormatDistance`, and a mouse
  ruler with draggable points.
- Look Around: `FindLookAround` near a point or framed on a place found by search, the view set
  inside the map, and its full-resolution image (`LookAroundSnapshot`).
- User location and tracking (`CenterOnUser`, `LocationFailed`), snapshot with pins and overlays,
  opening in Maps. For the location, the application declares `NSLocationUsageDescription` in
  its Plist Entries and the location entitlement in its signature, as the demo does.

**Documents, printing, text recognition.**

- **`NativePDFView`** (PDFKit): pages, stepped or fitted zoom, two-up, search and highlighting,
  thumbnails, printing.
- **`NativePrint`**: print a view or save it as PDF — text reflowed, a table over several pages,
  a Xojo canvas. A window in dark mode prints in the light appearance.
- **`NativeTextRecognizer`** and **`NativeRecognizedText`** (Vision): read the text of a picture or a
  file, look for a pattern such as a serial number, in accurate or fast mode, without blocking
  the interface. **`NativeCameraView`** reads what the camera sees, live. It needs the camera
  entitlement in the signature (Hardened Runtime) and `NSCameraUsageDescription`: without them,
  no prompt and no picture.

**Windows, panes, containers.**

- **`NativeSplitView`**: panes separated by dividers, with bounds, collapsible like the Finder's
  sidebar, keeping their size when the window resizes and their positions when it reopens. A
  pane takes an AppKit view or a `DesktopContainer`.
- **`NativeSheet`**: a Xojo window as a sheet, without blocking your code; the answer arrives
  through `Closed`. A second sheet waits its turn, and a sheet can carry another one.
- **`DesktopContainer` in AppKit views**: `NativeScrollView.SetDocumentContainer` scrolls a
  container (`FollowsFocus` brings the field taking focus into view),
  `NativeTableCellView.AddContainer` puts one in each cell, and `NativeControlHost.SyncContainer`
  realigns a container with its real place — Xojo locates it in window coordinates, and its
  canvases received wrong X/Y. **`SyncContainer` never shows a hidden view**: a collapsed pane
  stays collapsed.
- **`NativeCornerView`** (macOS 27): fixed, capsule, or concentric corners matching the window's.
- **`NativeRefreshController`** (macOS 27): pull to refresh on a table, an outline, a grid or a
  `NativeScrollView`. No effect before macOS 27.

**Tables.**

- **Custom cell views**, the counterpart of `DesktopTable`'s `Container` cells:
  `CellKinds.Custom`, the `CreateCellView` and `PrepareCellView` events, the
  `NativeTableCellView` class (`AddView` with Xojo's four `Lock` settings), and `RowForView` to
  find the row of a control placed in a cell. Cells are reused as AppKit does; the model's text
  still drives sorting, export and VoiceOver.
- **`AllowElasticScrolling`** on `NativeTableView` and `NativeOutlineView`, and in the
  `NativeTableViewControl` Inspector: False turns off the bounce at the end of scrolling.
- **`NativeLevelIndicator.ShowsEmptyStars`**: the empty stars of the Rating style (False by
  default, nothing changes without it).

**Sidebars.**

- **`ImageSize`**: your own picture larger than 18 points, a thumbnail or an avatar.
  `NativeSidebar` makes its rows taller to match. Set it before `BuildSidebarView`.
- **`RefuseDropOutright`**, requested by a buyer: called in `ShouldRefuseDrop`, it refuses the drop
  for the whole sidebar, without asking again for the sidebar as a whole. For a "trash" row that
  only takes the application's own items.

**Gestures, events, sharing, menu bar.**

- **`NativeGestures`**: trackpad pinch and rotation, pan, long press and multiple clicks on an
  ordinary `DesktopCanvas`, in the canvas's coordinates.
- **`NativeControlEvents`**: several actions on one control, each tied to a moment of the click;
  on macOS 27, also "value changed", "primary action" and "menu about to open". The control's
  usual action still arrives.
- **`NativeSharingPicker`**: the Share panel on demand, under a toolbar item, a control or a view,
  even for files still being written (`BeginPreparing`, `EndPreparing`); and
  **`NativeMenu.AddShareItem`**, the system's Share item.
- **`NativeStatusItem.SetPanel`**: a panel, a Xojo window, under the menu bar item (macOS 27's
  expanded interface).

**macOS 27 and macOS 26.** Every call is checked before it is made: nothing changes on older
systems.

- `Role` (`Tabs`, `ValueSelection`) on `NativeSegmentedControl`, `NativeToolbarItemGroup` and
  `NativeSegmentedButtonControl`: as `Tabs`, VoiceOver announces tabs.
- `NativeWorkspace`: `IsMultiTouchScreen`, `TouchSwipeNavigationEnabled`, `IgnoreGrammar` and
  `SpellDocumentTag`, and `SetPresentation` (Dock, menu bar, hot corners disabled).
- `BorderShape` on `NativeTextField` and `NativeSearchField` (macOS 26).

**Xojo 2026r4.**

- **`Picture.Template`** is honoured: `Cocoa.PictureIsTemplate` and `Cocoa.MarkTemplate`, and a
  picture marked Template is tinted like a symbol in the toolbar, menus, buttons, sidebars,
  tables and `NativeImageViewerControl`. Only active in the source edition compiled in Xojo
  2026r4 (see above).

**Fixed.**

- **`NativeTabPanelControl` repositions its children** when `TabPosition`, `BorderType` or
  `ControlSize` move the content area: Xojo placed them for tabs at the top, up to 26 points too
  high.
- **A label in a table cell** hands the click back to the table: on an already selected row, a
  `NativeTextField` kept it.

**The "unlicensed" notice** is larger (15 points). Under the IDE, it also shows for fifteen seconds
when the key is not valid, to show what a built application will display; running from the IDE
remains free, and `Licensed` always returns True there.

**Ten more traps in the reference**, the 70th to the 79th: the children of a tab panel, Xojo
containers in an AppKit view, `NSSplitView`, gestures, printing (two), sheets, corners, the
camera entitlement, and C functions from a framework Xojo does not link (`Soft Declare`).

## 1.8.2 — December 10, 2026

**No more IDE crash when your project has its own `NSRect`, `NSSize`… structures.**
Reported by a buyer, reproduced and fixed the same day.

- **The `Cocoa` module's structures are renamed**: `NSRectVDS`, `NSSizeVDS`, `NSPointVDS`,
  `NSRangeVDS`, `NSEdgeInsetsVDS` and `OSVersionVDS`, with the same fields. A project structure
  using one of the old names — common in inherited declare collections — crashed the IDE on
  Analyze or Run, even inside a Protected module and unused.
- **What to change in your code**: only if you name these types, e.g.
  `Var s As Cocoa.NSSize = grid.FittingSize` becomes `Cocoa.NSSizeVDS`. A whole-word Find &
  Replace on the six names is enough. Affected functions: `FittingSize`, `VisibleRect`,
  `CellFrame`, `ContentInsets`, `IntercellSpacing`, `ContentRect`, `MinimumSize`, `ViewFrame`,
  `NativeDockTile.Size`.
- **One more trap in the reference**, the 69th: why a single project structure is enough to bring
  the IDE down, and why a Protected module doesn't help.

## 1.8.1 — December 8, 2026

**Reordering the flat sidebar, and finding its order again.** Requested by a buyer after 1.8.0.
No existing signature changes.

- **`NativeSidebar` can be reordered by drag**: `AllowsReordering`, and the
  `ShouldRefuseMove(item, index)` and `ItemMoved(item, index)` events, as on `NativeTreeSidebar`.
  A row is dropped between two others, at AppKit's blue line, never onto one of them; `index` is
  its final rank, headers and separators included. Headers and separators cannot be picked up,
  nothing can be dropped above the first header, and the selected row stays selected, without
  `SelectionChanged`. The drag type is private to each sidebar: drops from outside
  (`AcceptDrop`) keep working alongside. Until now the buyer added these methods to the data
  source themselves, where 1.8.0 put its own for drops.
- **`NativeSidebar` keeps its order and selection**: `AutosaveName`, as on `NativeTreeSidebar`,
  stores the state in the application's preferences and reads it back when the window opens.
  `SaveState` and `RestoreState` now carry the order of the rows as well as the selected row, by
  tag (`SetTag`) and never by rank: a row without a tag follows its neighbour, a page added since
  keeps its place, a tag that has disappeared is ignored, and the old format still reads back.
  Reading an order back does not raise `ItemMoved`.
- **The demo**: the main window's sidebar can be reordered, each page staying in its section, and
  reopens in the order and on the page where it was left.
- **One more trap in the reference**, the 68th: a table only asks its drop question again when
  the cursor enters a row.

## 1.8.0 — December 7, 2026

**Added.**

- **The sidebars' context menu, on the targeted row**: `AttachMenu(menu)`, `ClickedItem` and the
  `ContextMenuOpening(item)` event, on `NativeSidebar` as on `NativeOutlineSidebar`. A right click
  opens the menu on the clicked row, circled by the system ring, without changing the selection —
  as in the Finder. `ContextMenuOpening` fires before the menu is shown, to gray out or rename
  items; `ClickedItem` can also be read in the menu's `Chosen`. Ctrl-Return opens the same menu on
  the selected row when the sidebar has focus.
- **Deselect everything**: `DeselectAll`, for both sidebars — for when the selection moves to
  another pane. `SelectionChanged` fires with -1. On `NativeSidebar`, `SelectedIndex = -1` does
  the same; until now a negative index was passed straight to AppKit.
- **A status symbol at the end of the row**: `SetTrailingSymbol`, for both sidebars — "read-only",
  "offline", where the Finder puts its eject button, but without the button. In the secondary
  label color, to the left of the badge if there is one; the label shortens to make room. Empty
  string = no symbol.
- **Drops on the sidebars**: `AcceptFileDrop`, `AcceptTextDrop`, `AcceptURLDrop` and
  `AcceptDragType`, with the `ShouldRefuseDrop` and `AcceptDrop(item, location, pasteboard)`
  events, for both sidebars. On an item (`OnItem`), as Mail files a dropped message onto a
  mailbox, or on the whole sidebar (`OnSidebar`), as the Finder adds a folder to its sidebar; a
  refusal on the item falls back to the sidebar. `DragFiles`, `DragText` and `DragHasType` can
  also be read on the sidebar, and the Finder's reference URLs (`file:///.file/id=…`) come out as
  real paths. Rows of a `NativeTableView` in the same application can be dropped too — onto a
  folder, for example, as one files messages in Mail.
- **`NativeTreeSidebar`, the tree sidebar**: folders within folders, at any depth, like Mail's
  mailboxes, with optional sections at the first level. `AddItem(parent, …)` returns the item's
  handle, always the same, valid wherever the item is moved; `InsertItem`, `Remove` (with its
  descendants), `MoveItem`, `ItemForTag`, and traversal with `ChildCount`, `ChildAt` and
  `ParentOf`. **Expansion and selection are remembered by tag**, never by position: they survive
  additions, moves and a complete rebuild — `AutosaveName` stores them on its own in the
  preferences, `SaveState` and `RestoreState` give them as JSON. Collapsing a folder keeps the
  state of its subfolders, as in the Finder. **Drag reordering** with `AllowsReordering`: between
  two rows or onto a folder, which opens; `ShouldRefuseMove` can refuse, `ItemMoved` follows.
  Everything the other two sidebars can do applies here: badges, symbols, context menu, drops.
- **The sidebar footer for all three sidebars**: `SetFooter` and `FooterClicked`, until now
  specific to `NativeSidebar`, also apply to `NativeOutlineSidebar` and `NativeTreeSidebar`.
  Existing code does not change.
- **Sidebar tooltips**: `SetToolTip`, for all three sidebars — to say on hover why an item is
  locked, what its badge counts. Without a tooltip, a truncated label is shown in full on hover,
  as in the Finder.
- **A macOS 26-style toolbar**: `SetImage` puts your own image on an item, as a template or in
  color; `SetColoredIcon` colors an SF symbol (hierarchical, palette, multicolor).
  `NativeWindowChrome.RepresentedFile` puts the file's or folder's icon in front of the title. The
  toolbar's search field keeps its history under the magnifier (`SetRecentsMenu`), from one launch
  to the next.
- **A filter field in the sidebar footer**: `SetFooterFilter` and the `FooterFilterChanged` event,
  next to the footer button, which becomes round.
- **More in the sidebars**: a detail text at the end of the row (`SetDetailText`) and a small
  button at the end of a section header (`SetSectionAccessory`, `SectionAccessoryClicked`).
- **Text in a glass capsule**: `NativeGlassEffectView.SetText`, centered, with a symbol.
- **`NativeInspectorView`, a ready-to-fill inspector**: collapsible sections, "label + control"
  rows aligned without a single coordinate, scrolling, and a search field that hides the rows that
  don't match it.
- **A code editor**: `NativeTextView` gains line numbers (`ShowLineNumbers`), change bars in the
  margin (`SetLineMark`), the color of a range (`SetTextColor`), a code font (`SetCodeFont`) and
  the caret position (`CaretLine`, `CaretColumn`, `SelectionChanged`).
- **Variable-value symbols**: `NativeSymbolEffect.SymbolImage` and an overload of
  `NativeImageView.ShowSymbol` set a value from 0 to 1 — `wifi` or `speaker.wave.3` light only
  the layers below that threshold, a gauge without drawing anything (macOS 13).
- **Changing a symbol with an animation**: `NativeSymbolEffect.Replace` and
  `NativeImageView.ReplaceSymbol`, with the `Transitions` enumeration — including `MagicReplace`,
  which draws the slash from `bell` to `bell.slash` (macOS 14, `MagicReplace` 15). No animation
  on an older system.
- **Hiding the cursor while typing**: `NativeCursor.HideUntilMouseMoves`, for an area you draw
  yourself.
- **Menus gain** the alternate item that appears while holding Option (`AddAlternateItem`), a
  keyboard shortcut per item (`SetShortcut`, `ModCommand` constants…), a colored, bold or italic
  title (`SetTitleStyle`, `ClearTitleStyle`) and a title composed in a `StyledText`
  (`SetStyledTitle`).
- **Child windows**: `NativeWindowStyle.AddChildWindow`, `RemoveChildWindow`, `ChildWindows` and
  `ParentWindow` — a palette that follows its window. Closing the parent hides its children
  without closing them: close them in its `Closing`.
- **The line under the title bar**: `NativeWindowStyle.SetTitlebarSeparator`. It applies to macOS
  11 to 15; on macOS 26 and later, the system no longer draws it.
- **A new demo window**, a three-pane web editor (⌘7).

**Fixed.**

- **A toolbar menu as a pure pop-up menu** (`NativeMenuToolbarItem`, `OpensMenuOnClick`) now
  shows its first entry; AppKit reserved it for the button.
- **`ClearCellTextColor`** returns a table cell to its ordinary text color; the rows used to have
  to be rebuilt.
- **The gray selection of the sidebars**, `EmphasizedSelection = False`: in light mode, the label
  and the icon turned white on light gray. They now stay black and in color, as in the Finder. An
  item's badge also stays readable when a drop highlights it.
- **The sidebar footer**: its symbol no longer touches its label.

## 1.7.2 — November 19, 2026

**The rule, the icon and the collapse.** Three touch-ups requested after 1.7.1. No existing
signature changes.

- **The row icon at the title's level** in a `Subtitle` cell as soon as `SubtitleLines` is 2 or
  3, like Mail's flags and marks; it used to be centered in the row, between the title and the
  second subtitle line. On a one-line subtitle, nothing changes.
- **`NativeWindowChrome.SetCanCollapse(area, allow)`**: whether the sidebar or the inspector can
  collapse. At `False`, dragging stops at the minimum width — for an application with no sidebar
  button, where a pane collapsed by dragging could not come back. `ToggleSidebar` no longer
  collapses it either. `True` by default, as before.

**Fixed.**

- **The Mail-style rule ran under the row icon**: at `SeparatorInset = 0`, it started at the
  beginning of the column, before the `SetRowIcon` or `SetRowImage` icon, and an inset had to be
  set by hand, wrong as soon as the icon or the style changed. It now starts at the text, read
  from the row itself, after the icon, whatever the style.
- **The rule ran to the edge of the table.** It now ends where the selection ends: at the same
  margin as it in Inset style, like Mail, at the edge in FullWidth. Measured to the pixel, in
  light and dark, with and without a frozen column.
- The reference now states that `SeparatorInset` counts from the table's edge, not the column's.

## 1.7.1 — November 18, 2026

**The Mail-style table.** Requested by a user, after moving to 1.7.0. No existing signature
changes.

- **`NativeTableView.SectionRowHeight`**: the height of section rows, title centered in it —
  62-point rows with 24 or 30 sections, like Mail's list. Zero by default: the height AppKit
  gives them according to the style (28 points in FullWidth), never `RowHeight`. The table
  answers `tableView:heightOfRow:` only if it is set; measured on 101,000 rows, no cost.
- **`SectionFontWeight` and `SectionLabelColor`**: the weight and color of the title, with the
  types of `NativeTextField`. System grays follow dark mode, which a `Color` set on the first
  column does not. In the Binder: 24 points, semibold, secondary gray.
- **Mail-style cells.** `SubtitleLines` gives the subtitle of a `Subtitle` cell two or three
  lines, the last ending in "…"; `SubtitleTopInset` puts some air above the title.
  `SeparatorStyle = Separators.Inset` draws a rule between rows, offset to the text
  (`SeparatorInset`, or by itself at the start of the first text column), hidden next to the
  selection, around sections and under the last row; it follows dark mode and runs unbroken
  between the frozen part and the scrolling one.
- **The Binder becomes a Mail-style list**: a two-line preview of each document under its name,
  rules instead of alternating colors. Its Demo menu entry is now called **NSTable Demo**
  (**Classeur - NSTable** in French).

**Fixed.**

- **The section title was clipped at the top** when `RowHeight` exceeded the height of a
  section: 13 points lost with 62-point rows. It stays centered, whatever the height.
- **In dark mode, a table's frozen part** had a darker background than the rest — on sections and
  the space before them — and **a black header**. It now renders the exact pixel of the table,
  wallpaper tint included, in light and dark.
- **A blue frame surrounded the frozen part** of a table as soon as its columns were clicked:
  the focus ring of the frozen table. It is no longer shown, as with the main table.
- **`NativeSidebar` badges were unreadable in dark mode**: their background stayed in the
  appearance in which the cell was built. They now follow the light/dark switch.
- **One more trap in the reference**, the 67th: a system color converted to a `CGColor` stays
  in the appearance of the moment and loses the wallpaper tint.

## 1.7.0 — November 9, 2026

**Tables.** `NativeTableView` gains what a real document binder needs, and the demo a **Binder**
window (⌘5) that grows with each addition.

- **`NativeTableView.CellClicked(row, column, x, y)`**: the single click, with the cell AND the
  point in the cell, counted from its top left corner — enough to open a menu at the clicked
  spot. `row` and `column` are the model's, whatever the sort and column order.
- **`CellKinds.Image`: an image in any column**, where `SetRowImage` only places one at the head
  of the first. `SetCellImage(row, column, picture)` for your own thumbnail,
  `SetCellSymbol(row, column, name)` for a system symbol, tinted by `SetCellTextColor`. Shrunk
  without distortion, never enlarged, placed according to the cell's alignment; the cell's text
  becomes what VoiceOver reads, and remains the sort key.
- **`SetColumnWidths("44,84,*,90,10%")`: widths that follow the window.** Points, percentages of
  the available width, shares of what remains (`*`, `2*`), recalculated at each resize; the table
  fills its area to the point. A drag in the header keeps the column's unit — and its width in a
  window that is too narrow, the table then scrolling horizontally —, and `ColumnWidths` returns
  the current expression, to be stored in the preferences. `SetColumnWidth(column, width)` sets a
  width in points. Without an expression, nothing changes.
- **Section rows: `AddSectionRow(title)`**, AppKit's group row — a title across the full width,
  stuck to the top while its section scrolls. It cannot be selected (the arrows skip it), cannot
  be dragged, raises no click; the default sort sorts within each section. `SetRowIsGroup` and
  `RowIsGroup` for an existing row. In the Binder, the "Group by type" button.
- **Frozen columns: `FrozenColumns = 2`.** The first columns stay in place when the table
  scrolls sideways. Two `NSTableView`s on a single model, the second set as a floating view of
  the same `NSScrollView`: vertical scrolling, inertia included, selection, focus, sorting,
  widths, sections and animated operations pass from one half to the other, and VoiceOver reads a
  single table. Column indices do not change, nor does `Handle`. A column moves within either
  side of the boundary, never across it. The frozen part is opaque and its columns keep their
  width under a width expression; sections do not float while columns are frozen. Row swiping
  takes place on the frozen part, which always fits in the view: the full gesture validates the
  action there, and on the scrolling columns the horizontal gesture scrolls the table. Zero by
  default: nothing changes for those who don't use it. In the Binder, the preview and the name.
- **`ColumnAtPoint` returns the model's column**, and `CellFrame` takes it, even after the user
  moves a column. Both used to confuse the displayed order with the model's.
- **The sidebar refits itself.** The source-list style widens the list beyond its visible area;
  `NativeSidebar` and `NativeOutlineSidebar` now correct this on their own, on opening and at
  each size change — divider, collapse, window. The `Refit` call deferred after opening is no
  longer needed; it remains public and without side effects.
- **A sidebar label that is too long ends with "…"**. It used to wrap, and the second line fell
  outside the cell: "Tous les documents" was displayed as "Tous les", with nothing to say a word
  was missing.

**The inspector, continued.** Seven additions requested by the same buyer as 1.6.3, after moving
to 1.6.3: the declares that were still missing for them. No existing signature changes.

- **`NativePopupButton.SetItemSystemFont(index, design)`**: New York, SF Rounded or SF Mono, the
  variants of the system font, which have no family name to give to `SetItemFont`.
- **`NativePopupButton.SetItemTitle(index, title)`**: rename an item in place, menu open or not,
  keeping its image and font.
- **`NativePopupButton.SetItemSymbol` takes a description for VoiceOver**, as an optional third
  parameter; on the icon of a pop-up menu with no title, it is the button's name.
- **`NativeStatusItem.SetMenuItemShortcut(index, key, modifiers)`**: change an item's shortcut
  after the fact, for a shortcut the user records.
- **`NativeTextField.FontWeight` and `LabelColor`**: semibold, medium or any other weight, and
  the system grays (secondary, tertiary…), which follow dark mode — a group's title under a
  section's bold title.
- **`NativeButton.SetControlSize` also sets the font**, like that of `NativeTextField`: a `Small`
  checkbox in a Get Info window gets its 11 points. Until now it kept the 13-point font.
- **How a field was left, and staying in it on Tab**: `NativeTextField.EndedBy` reports Return,
  Tab, Shift-Tab, Escape or a click, in `Accepted` as in `EditingEnded`; the
  **`TabPressed(backward)`** event keeps the keyboard in the field if it returns True — the only
  field of an inspector, whose Tab used to jump to the toolbar's search field. Without
  `nextKeyView`, which macOS 27 rewrites on its own.
- **The reference clarifies two points**: the resizing mask of `NativeScrollView`, which is 0
  when it is placed by hand, and `SetItemPicture`, whose `pointSize` is the longest side of the
  image.
## 1.6.3 — November 4, 2026

**The inspector.** Six small additions and one class, requested by the buyer who is building a
Pages-style inspector and a Get Info window with our controls. No existing signature changes:
everything is a new method or an optional parameter.

- **`ToolTip` on every control**, next to `Enabled`: `NativeButton`, `NativePopupButton`,
  `NativeSegmentedControl`, `NativeColorWell`, `NativeSwitch`, `NativeSlider`, `NativeStepper`,
  `NativeTextField`, `NativeDatePicker`, `NativeComboBox`, `NativeSearchField`,
  `NativeLevelIndicator`, `NativeTokenField`, `NativePathControl`, `NativeComboButton`. And
  **`NativeSegmentedControl.SetSegmentToolTip(index, text)`**: one tooltip per segment.
- **The font of `NativeTextField`**: `FontSize` and `Bold`, and **`SetControlSize`**, which sets
  the control size AND the font — `Small` gives the 11 points of an inspector. AppKit does not
  tie the two together on its own.
- **A password field**: `New NativeTextField("", NativeTextField.Bezels.Square, True)` creates
  an `NSSecureTextField`, with `Accepted`, `Changed` and the rest. `IsSecure` reports it.
- **Input that counts when leaving the field**: `NativeTextField.AcceptsOnEndEditing = True`
  makes `Accepted` fire on Tab or on a click elsewhere too, not only on Return — inspector-style
  input. And an **`EditingEnded(text)`** event, for leaving the field whatever the cause.
- **Images, symbols and fonts in `NativePopupButton` items**: `SetItemPicture` for a color
  swatch, `SetItemSymbol` — on the first item of a pull-down menu, it is the button's icon, the
  Finder's “…” —, and `SetItemFont`, each font in its own face, like the Pages menu.
- **`NativeStatusItem`**: a shortcut shown on an item (`AddMenuItem(title, key,
  modifiers)`, with `ModCommand`, `ModShift`, `ModOption`, `ModControl`), and the symbol at the
  `Large` scale of the system extras (`SetSymbol(…, scale)`).
- **New class `NativeScrollView`**: an `NSScrollView` around a view of your own, for an
  inspector taller than its window. `UseFlippedDocument(height)` then `AddView`, as in a
  popover; or `SetDocumentView` for an existing view — a `MakeFlippedContainer` filled with
  controls created with `New`. The view follows the visible width; by default, vertical
  scrolling only, with no border and no background. No Xojo `DesktopContainer` for now.
- **Documented**: `NativeSegmentedControl.SelectedIndex = -1` selects no segment, for a value
  that is none of them. It already worked; the reference did not say so.
- **In the demo**: the “Export settings” bubble on the Popover page becomes an inspector taller
  than itself — destination, password and the Export button are below, reached by scrolling.
  Color swatches in front of the colors, each font in its own face and the pull-down's “…” on the Native Buttons, Menus and Fields page; one tooltip per segment and a
  segmented control with no segment chosen; and on the Grid and Stack page, the form becomes an inspector — bold
  title, 11-point labels, a symbol per format, a destination that counts as soon as you leave
  the field, a password field, a tooltip on every setting. The menu bar extra shows its shortcuts, at the large scale. The inspector excerpts show each new feature with its code.
- 105 classes, 897 public methods, 66 documented traps.

## 1.6.2 — November 3, 2026

**Switching off what does not apply, and a bubble under the toolbar.** Three small additions
requested by the buyer of 1.6.1, who is building a Pages Format panel–style inspector with our
controls. Nothing existing changes.

- **`Enabled` on every control.** Only `NativeButton` had it. The other fourteen now have it,
  and the table too: `NativePopupButton`, `NativeSegmentedControl`, `NativeColorWell`, `NativeSwitch`,
  `NativeSlider`, `NativeStepper`, `NativeTextField`, `NativeDatePicker`, `NativeComboBox`,
  `NativeSearchField`, `NativeLevelIndicator`, `NativeTokenField`, `NativePathControl`,
  `NativeComboButton`. Dimmed, and deaf to the mouse and the keyboard alike.
- **`NativeSegmentedControl.SetSegmentEnabled(index, enabled)`** and `IsSegmentEnabled`: one
  segment off, the others active — Pages dims “decrease indent” at the left margin.
- **Fixed: a hosted droppable control that was disabled stayed clickable.** Eleven of them —
  `NativeColorWellControl`, `NativeComboButtonControl`, `NativeDatePickerControl`,
  `NativeLevelIndicatorControl`, `NativePathBarControl`, `NativeSearchFieldControl`,
  `NativeSegmentedButtonControl`, `NativeStepperControl`, `NativeSwitchControl`,
  `NativeTableViewControl`, `NativeTokenFieldControl` — left their AppKit control on beneath a
  disabled canvas, drawn as active and acting as such. They now follow their `Enabled`
  and offer `SetEnabled`, like `NativeIconButtonControl` since 1.2.1. `NativeTableView` also
  gained `Enabled`.
- **`NativePopover.Show(item As NativeToolbarItem)`**: the bubble under a toolbar button, like
  the “Aa” in Notes. macOS 14; before that, the item's view if it has one.
- **In the demo**: the Reset button of the momentary segments is disabled; the switch in the
  filled bubble disables the compression rate and the format; and the toolbar's Folder item
  opens that same bubble under itself.
- 104 classes, 878 public methods, 66 documented traps.

## 1.6.1 — October 20, 2026

**Images that are not symbols, and Mail's swipe.** Three requests from the same buyer, who is
building an illustrated-guides application with VDSTools. No existing signature changes:
everything is added, or takes an optional parameter.

- **`NativeButton.SetPicture(source, pointSize)`** — and `NativeIconButtonControl.SetPicture`.
  A buyer saw a palette button (`PushOnPushOff`, `AccessoryBar`) stay empty with a `Picture`
  made from PNGs. **A probe in the demo did not reproduce it**: eight variants — Picture kept or
  released, before or after the type, with or without `Refit`, offscreen and onscreen — all drew
  their image. It found something else: a 32-pixel image came out **32 points and overflowed**
  the button. Now `pointSize` sets the size, and the button **shrinks** an oversized image
  (`ProportionallyDown`) instead of letting it overflow. The conversion goes through the new
  `Cocoa.ImageFromPicture`, the path that worked for him.
- **`Cocoa.ImageFromPicture(pic, pointSize)`**: a `Picture` as an `NSImage` the way Apple wants
  them — a size in points, **one representation per resolution**. A multi-resolution Picture
  keeps its 1x and its 2x.
- **A menu item image that is not a symbol.** `NativeMenu.AddItem(title, pic)` for a `Picture`,
  and **`AddItem(title, file)` for the icon the Finder shows** for a file or an application —
  what Apple recommends for a “Move to” menu: all densities, nothing to produce. `SetPicture(index, pic)` and
  `SetFileIcon(index, file)` for an existing item, and `Cocoa.IconForFile` for the rest. 16
  points, visible under macOS 27.
  *Note:* `AddItem("title", Nil)` no longer compiles — Xojo cannot choose between Picture and
  FolderItem; without an image, `AddItem("title")` is enough.
- **Swipe actions on `NativeTableView`**, as in Mail and Notes. The `RowActions(row, edge)`
  event asks for the buttons of an edge, `AddRowAction(title, symbol,
  destructive, background)` adds them — several per edge, each in its own color if needed —,
  and `RowActionChosen(row, edge, index)` says which one was clicked. The
  table deletes nothing by itself: the application calls `RemoveRow`. **The full swipe
  triggers the first action**, as in Mail — provided the row fits entirely in the view (see
  below).
- **`NativeTableView.SetColumnLevel(column, style, maximum, editable)`**: the gauge of a
  `CellKinds.Level` column takes the four `NSLevelIndicator` styles — continuous bar (the
  default), segmented bar, relevancy, and **stars** (`Rating`). When editable, it is set by
  clicking, and the value goes out in `CellChanged` like a checked box. A way to replace
  hand-drawn stars with the system's.
  **And per cell**: `SetCellLevelStyle(row, column, style)` gives a row a different style
  from its column's — stars here, segments there. Stored in the row like a cell's alignment,
  it follows the row when sorting.
- **Fixed in the documentation**: the reference said `CopyOSHandle` returned an object you
  became the owner of — that has been false since October 9; and the `SetButtonType` comment
  claimed the image was reset — the probe showed it survives.
- **In the demo**: the `AccessoryBar` button of the bezels board carries a 16-point Picture;
  the enriched menu has a “Move to” submenu with the icons of TextEdit, Preview and Finder; the
  large table on the Table page offers **Pin** and **Done** when swiping right, **Delete** when
  swiping left. Its last column becomes a **rating** you give by clicking — in stars, and on
  three rows in segments, bar or relevancy strokes.
- **Fixed: `SetColumnVisible` let the table overflow.** Hiding a column makes the last one
  fill the space — by design. But when the column came back, the last one stayed widened, and a
  horizontal scroll bar appeared. It now returns to the width given to `AddColumn`.
- **Trap 66: a table that scrolls horizontally loses its swipe.** Horizontal gestures go to the
  buttons instead of scrolling, and the full swipe no longer triggers anything. This is not an
  AppKit limit: the property exists (`allowsFullSwipe`, absent from the public header, true by
  default); the demo table overflowed by a few points. Brought back within its width,
  everything worked.
- 104 classes, 864 public methods, 66 documented traps.

## 1.6.0 — October 19, 2026: “the template”

**The underside of the table is redone, and nothing above it moves.** No signature has changed,
no method has been added or removed: the 39 public methods that take a row index still take
it. Only one property is added, natural sorting, and it is off by default. What changes is what is underneath — and why three defects of the same
family can no longer occur.

- **Sixteen parallel arrays become a list of rows.** Text, subtitles, tooltips, labels, the two
  colors and their flags, bold, the two alignments and their flags, the icon, the image, the
  row label: all of it lived in sixteen arrays indexed by row × column. **Six places** had to
  walk through all of them — add, insert, remove, clear, move, sort — and forgetting one only
  showed on the first sort, on an attribute and not on the text. It happened **three times in
  two months**: `MoveRowModel`, which only copied the text and the icon, `SortBy`, which forgot
  the subtitles from 1.3.2 to 1.5.0, and the labels, which nearly followed. Now a row is an
  object, `NativeTableRow`: moving it moves everything it carries.
- **`SortBy` and `MoveRowModel` shrink by half** — there are no arrays left to rebuild, only a
  list to permute.
- **Each row carries a number that is never reused.** It is not exposed yet: it is the hook for
  the virtual data source, which will designate rows by identifier rather than by index.
- **The trial and the bench run on demand**, under `#If DebugBuild`: they do not exist in a
  built application, and the distributed demo does not carry them — the lesson of 1.3.1, when a
  measuring loop shipped.
- **Measured before being published**, and the result decided the form. A bench fills, sorts,
  inserts into and empties a table of 1,000, 10,000, then 100,000 rows, on 1.5.1 and then on
  each draft of 1.6.0. At 100,000 rows and five columns:

  | | 1.5.1 (flat) | object | + laziness | **1.6.0 released** |
  |---|---:|---:|---:|---:|
  | Fill | 423.6 ms | 507.7 | 310.4 | **284.6 ms** |
  | Sort | 471.3 ms | 127.3 | 128.2 | **117.4 ms** |
  | 100 insertions in the middle | 126.0 ms | 12.6 | 11.4 | **9.7 ms** |
  | Clear | 4.7 ms | 62.4 | 40.7 | 10.4 ms |
  | Memory | 64.2 MB | 218.3 | 145.3 | **40.1 MB** |

  The last column is measured **on the shipped code**, guards included; three earlier passes
  gave 275 to 285 ms and 40.1 to 40.2 MB.

  The first draft **tripled the memory**: thirteen small arrays per row, and an array's header
  costs more than its five slots. Filling them only on demand gave back a third; they had to
  be moved out into a **style object created on first write** for the rest to go. An ordinary
  row now carries two objects — itself and its text — where the flat model allocated each
  cell's style, used or not.
- **An old defect, found by the trial without looking for it — in the table AND in the
  tree.** `InsertRow`, `RemoveRow`, `MoveRow` on one side, `InsertNode`, `RemoveNode`,
  `MoveNode` on the other, called AppKit without checking that it shared the model's count.
  But `AddRow` and `AddNode` only touch the model — that is what makes them fast in a loop,
  leaving the caller to call `Reload` at the end. A few additions followed by an animated
  operation **without** `Reload` therefore told AppKit about a change to rows or children it
  did not know existed: it raised an exception. And an **Objective-C** exception goes through
  Xojo's `Try` as if it were not there — it went up to AppKit's handler, which logged it to
  the system journal and **silently abandoned** the Xojo event in progress. No dialog, no
  crash, no report. **19 exceptions over the session before the fix, none after.** This is the
  documented **64th trap**.
- **The first fix for the tree was wrong, and that is the 65th trap.** To find out whether
  AppKit was behind, it asked `numberOfChildrenOfItem:` — which **queries the data source**, and
  so returns the model's count. The guard compared the model to itself and always said yes; the
  trial tripped on a move. Measured at the same instant: `numberOfRows` returned 3,
  `numberOfChildrenOfItem:` returned 6. The table now guards itself with `numberOfRows`,
  which does return what AppKit holds; the tree keeps its own flag, raised by `AddNode` and
  lowered by a full `Reload`. **A deterministic scenario reproduces the defect in each —
  AppKit at 3, model at 6 — and passes.**
- **And verified before being published**: a randomized trial — 400 operations, **7,125
  attribute checks**, five families reread on every row at every turn — finds no discrepancy.
  It is what proves this version's promise; the rest is only speed.
- **Natural sorting, as an option: `SortsNaturally`.** The default sort is alphabetical: it
  puts “Task 10” before “Task 2”, and “Task 100000” between 100 and 101. When checked, it reads
  each run of digits as a number, like the Finder and the tables of a Swift application. It
  is **off by default** — yesterday's sort stays today's until you ask for something else —,
  also settable in the Inspector of `NativeTableViewControl`, and a table already sorted by a
  header click is re-sorted at once, raising `SortChanged` first. One key per row
  rather than a comparator: `localizedStandardCompare:` would have taken some 1.7 million
  calls for 100,000 rows.
- **The demo shows it**: a **“100,000 rows”** button on the Table page fills the table with
  `AddTableRow` then a single `Reload`, and displays the time taken. You then sort by
  “Task”, check **Natural sort** just below, and the order fixes itself before your eyes. A
  second click on the button restores the five tasks.
- 104 classes, 853 public methods, 65 documented traps.

**What a buyer should expect from it: nothing, unless they check natural sorting.** If
anything changes for you in this version, it is a defect — report it, it will be fixed as a priority. It is precisely so that we can say this
that this work has its own version, separate from the additions of 1.5.0.


## 1.5.1 — October 15, 2026

**Two fixes, no new feature** — this time the third digit says what it usually says.

- **`ObjCClass`'s log did not speak at the right time.** Added the day before to report that a
  method grafted onto a class created at runtime does not replace the one already there, it
  spoke **in both cases**: when another implementation had taken the place, and when it was
  simply ours, put there by a previous instance of the same class. A buyer counted dozens of
  lines when opening two windows — `VDSButtonTarget`, `VDSTextFieldTarget`, `VDSFlippedView`…
  — with the only one that concerned him somewhere in the middle. The library now **compares
  the implementations**: it stays silent when the one in place is its own, and names the class
  and the selector when it differs.
- **Trap 63 is rewritten.** It rested on a buyer's case that it was not the cause of: the person
  measured that their wrapper was not in the project during the run in question. The mechanism
  is real and remains described — a class created at runtime belongs to no one, and an
  application that grafts onto ours takes the place without our knowing. What has been removed
  is the attribution.
- **A 1.5.0 warning blamed correct usage.** `OpensMenuOnClick` set BEFORE the item was added to
  the bar — what the reference advises and what the demo does — wrote “no remembered target” to
  the log at launch: the bar had not wired anything yet, so there was nothing to put back. The
  case is now silent. **And it hid a real hole**: the bar only remembered its target for items
  that respond to clicks, so a pull-down menu added as is could never become an action button
  again — it had never seen the target. It is now remembered for every item added.
- **`SymbolWeights` and `SymbolScales` were named without being documented**: the signature of
  `SetIcon` cited them, the list of `NativeToolbarItem` enumerations only showed
  `ItemStyles`. The values of both are now listed there. Reported by the same buyer, who
  found `SymbolWeights.Light` by trying it.

Nothing else changes: no signature, no behavior.


## 1.5.0 — October 14, 2026

**Everything the table couldn't do yet.** Forty-six more methods and seven more properties on
`NativeTableView` — the gaps in its API filled, a sorting bug found while filling them, and the
incoming drop that closes 1.4.0. Nothing that compiled yesterday compiles any differently: no
signature changes.

- **Sorting left the subtitles in place.** `SortBy` rebuilt ten parallel arrays and forgot the
  eleventh: the text moved to another row, the subtitle stayed where it was. Present since 1.3.2,
  found while rereading the method to add the tags. Same family as the `MoveRowModel` bug fixed in
  September — a parallel array added without going through the **six** places that touch the model.
- **The missing getters**: `CellBackground`, `CellHasBackground`, `CellTextColor`,
  `CellHasTextColor`, `CellBold`, `CellAlignment`, `CellVerticalAlignment`, `RowIcon`, `RowImage`,
  `ColumnTitle`, `ColumnWidth`, `ColumnKind`, `ColumnAlignment`, `ColumnVerticalAlignment`. An API
  that writes without reading back forces the caller to keep its own registry, and two registries
  end up diverging.
- **Hit testing**: `RowAtPoint`, `ColumnAtPoint`, `CellFrame`, in host view coordinates, origin at
  the top left — those of `MouseDown`. This is what was missing to open a contextual menu on the
  right row, the selection not being enough.
- **Scrolling and insets**: `ScrollPosition`, `ScrollPositionX`, `SetContentInsets`,
  `ContentInsets`, `AutoHidesScrollers`, `HasVerticalScroller`, `HasHorizontalScroller`. The
  insets are mostly for a table placed under a translucent title bar, whose first row would
  otherwise start under the blur.
- **Selection**: `AllowsEmptySelection` — when `False`, the table always keeps one row selected —
  and `SelectAll`.
- **Columns**: `SetColumnTitle` renames without recreating, `SetColumnVisible` and `ColumnVisible`
  hide without shifting the indices.
- **Free-form tags**: `SetRowTag`, `SetCellTag`, `SetColumnTag` and their getters. A tag
  **travels with its row** — sort, move, insert, delete — whereas a parallel array kept by the
  caller shifts at the first sort without a word.
- **Per-cell tooltip**: `SetCellTooltip`, where Xojo has only one per control.
- **Mixed-state checkbox**: `SetColumnAllowsMixedState`, `SetCellCheckState`, `CellCheckState`,
  the `CheckStates` enumeration. `NSControlStateValueMixed` is **-1**, not 2.
- **Editing and grid**: `EditCell` opens a cell's editor from code, `SetGridColor` and
  `ClearGridColor` tint the grid lines.
- **Delimited text and files**: `Content` readable and writable, `ImportDelimited` and
  `ExportDelimited` with RFC 4180 quoting in both directions.

The demo's Table page shows the four that are visible: the cell tooltip, the mixed-state checkbox,
the hidden column and the content insets.

The placeable control exposes nothing new in the Inspector: all of this is called on the table it
hosts, through `Table()`. Found by reading the API of the `DesktopTable` that Xojo 2026r3 adds to
its framework — what we were missing was named there.

### The incoming drop

**The table accepts what comes from outside** — the missing half of 1.4.0. Since that release, a
row could leave for TextEdit or Mail; the table, however, accepted only its own rows, and only if
reordering was allowed.

- **`AcceptDragType`**, with the two shortcuts **`AcceptFileDrop`** and **`AcceptTextDrop`**, and
  **`ClearDragTypes`** to accept nothing again. Nothing is accepted until a type is requested: a
  table that said yes to everything would show a drop cursor over what it can't read. The shortcuts
  **read** the system constant instead of copying its text — a copied string goes stale without
  warning, and the drop would then fail silently.
- **`AcceptDrop`** says that the drop happened, with the row AND the place: `OnRow` on the row,
  `BetweenRows` on an edge — `row` is then the rank of the edge —, `OnTable` outside any row.
- **`ShouldRefuseDrop`** to refuse on hover, before the user lets go. It asks what to **refuse**,
  like `ShouldRefuseColumnReorder`: with no handler attached, an event that returns a Boolean
  returns `False`, so asking the question the other way around would make every drop refused for a
  caller who has nevertheless requested a type.
- **`DragFiles`**, **`DragText`** and **`DragHasType`**, shared: read what the drop carries
  without a single `Declare`, the counterpart of `AddDragType`, which writes. `DragText` returns
  **one line per item** — a three-line drop carries three, and the pasteboard queried as a block
  would return only the first.
- **A drop coming from outside is a COPY.** What comes from elsewhere isn't ours, and another
  application shouldn't see its item go away; reordering remains a move.
- **The private drag type is specific to EACH table**, not to the class — a defect that had been
  dormant since 1.1.0, found while writing the two-table demo. A class constant made both write the
  same type: dragging a row from one to the other made the drag look like an internal reorder, and
  the index written by the source table was read as an index of the destination table. Intended
  consequence: to pass a row from one table to the other, you write a **public type** in
  `WritingRow` and the other reads it back through `DragText` — the two tables then know nothing of
  each other, and the same row can just as well be dropped into TextEdit. Also applies to two
  outlines.
- **The outline refuses** a drop coming from outside: its source methods are its own, in terms of
  node and child index rather than row. Nothing crashes, the cursor says no.

### Three buyer requests, outside the table

- **`NativeMenuToolbarItem.OpensMenuOnClick`**: a PURE drop-down menu, where a click opens the menu
  instead of triggering an action and reserving the menu for a long press — Mail's sort button.
  It all comes down to the action: AppKit turns an `NSMenuToolbarItem` into a two-part button as
  soon as it has one. The property removes it, and **restores the chevron by passing it through
  its opposite**: without that round trip, AppKit draws it even though `ShowsIndicator` is
  `False`. Reported by the buyer, reproduced here.
- **`SetIcon` accepts a symbol weight and scale**, through two enumerations, `SymbolWeights` and
  `SymbolScales`. **Not a `Double`**, as the request suggested: `NSFontWeightRegular` is ZERO, and
  a default of zero couldn't tell “regular weight” from “touch nothing”. The nine weights are
  **read** from AppKit's exported constants, through the new `Cocoa.ExportedDouble`, rather than
  copied.
- **The demo shows them**: Toolbar page of the main window, two more checkboxes — the click that
  opens the menu, and the symbol in light weight — next to the one that already existed for the
  chevron.
- **`ObjCClass`'s silence is broken.** Grafting a method onto a runtime-created class that already
  has it did nothing, without a word — and that is what cost a buyer two versions, whose wrapper
  for `pasteboardWriterForRow:` held the name `VDSTableDS`: ours was never installed and
  `WritingRow` never fired. The library now says so in the log, and it is the documented
  **63rd trap**.

The demo's Table page now carries **two tables**: the large one, and a narrow “Completed” list
beside it, with a note of explanation under it rather than at the bottom of the page. A task goes
from one to the other and back, onto a row or between two; the small one **refuses on hover**
what it already has, which shows `ShouldRefuseDrop` at work.

And it arrives **as it was picked up** — icon and subtitle included. The dragged item carries
**two flavors**: `public.utf8-plain-text` for the rest of the world, which can only take a string,
and a type of our own that carries the title, the subtitle and the icon name. Each takes what it
can read: TextEdit receives the title alone, the other table receives the whole task. That is what
the second parameter of `AddDragType` is for, and the `uti` of `DragText`. The demo uses
`CellSubtitle` and `RowIcon` here, two of the getters added above.

A file from the Finder and text from TextEdit arrive as well, and the hookups go through
`AddHandler maTable.Table.AcceptDrop`, the placeable control not relaying these events.

The application now opens **both its windows** at launch, the main one in front.

**102 classes, 853 public methods, 63 documented traps.**

### And what comes next, already named

**1.6.0 will be “the template”.** Everything above is ADDITIVE — no signature changes, nothing
that compiled yesterday compiles any differently, and the only two fixes are named above. The next
one will redo the underside of the table: the sixteen parallel arrays that store the text, the
styles, the tags and the icons will become a list of rows with an **identifier**, and these
attributes will follow their row by construction rather than by discipline. The public signatures
won't move either — they will still take a rank —, but the underside will be new, and it is better
for that to carry its own number.

This is what will open the **virtual data source**: a table that no longer keeps its rows and asks
the application for them, for lists that run into the hundreds of thousands.


## 1.4.0 — October 14, 2026

**A row can leave the table without the table reordering itself.**

- **`AllowsRowDragging`**, new and independent of `AllowsRowReordering`. Until now, reordering
  controlled everything: at `False`, `pasteboardWriterForRow:` returned `Nil` and the source mask
  dropped to zero — so **no drag started**, not even toward a sidebar or another application. The
  name said “reorder”, the code said “all dragging”. The two now combine freely: reorder only,
  drag out only, both, or neither.
- **Dragging to another application** is allowed for the first time, as a COPY: the source mask
  was only set for local drags.
- **`WritingRow`** and **`AddDragType`**: the event is raised the moment the row is picked up, and
  the method adds one more type there without writing a single `Declare`. The placeable control
  doesn't relay it: you hook it on the table it hosts, `AddHandler myTable.Table.WritingRow,
  AddressOf …`, `Table()` being there for what the Inspector doesn't expose. What the table writes
  on its own is the row's index, under a private type that means nothing outside it: without that,
  a drop onto Mail or the Finder received nothing.
- The card and the stack follow in every case, since they depended only on the drag.
- The placeable control exposes the property in the Inspector, next to `AllowsRowReordering`.
- 102 classes, 805 public methods, 62 documented traps.

Reported by the same buyer, who worked around it by replacing `pasteboardWriterForRow:` and
resetting the mask after every change: both hooks can go.


## 1.3.4 — October 12, 2026

**The cursor carries something outside the table**, and the card no longer has a light edge.

- **A stack follows the cursor outside.** The drag shadow is a view placed INSIDE the table: it
  could show nothing beyond its edges, and AppKit's image was emptied for lack of usable content.
  So the cursor carried nothing as soon as you left the list — awkward when rows are dropped
  elsewhere, on a sidebar for example. The library now composes a **Mail-style stack**: up to three
  offset thumbnails, and a red badge counting the rows beyond a single one.
- **One or the other, never both**: the card while inside the table, the stack as soon as you leave
  it. Shown together, they stepped on each other — confirmed on screen. The swap happens **on the
  source side**, in `draggingSession:movedToPoint:`: a view that is no longer the destination has
  nothing more to say about the drag items, whereas the source holds its session from one end to
  the other, wherever the cursor goes.
- **The thumbnail is a PIECE of the row, at its actual size**, not the whole row scaled down: a row
  is wide and short, and shrunk it becomes a banner you can no longer read anything on.
- **Counting the rows is left to AppKit**, which already draws its red badge: adding a second one
  would have given two.
- **The two light bands at the top and bottom of the card** had two causes, both fixed. The
  snapshot first: `rectOfRow` returns the row AND the space that separates it from the next one,
  and that space is table background; it now stops where the row stops, the spacing being read from
  `intercellSpacing` rather than hard-coded. The card next: it kept four points of margin at the
  top and bottom so that its edge wouldn't eat into the content, and those four points showed its
  own background — white in the light appearance — above a blue selected row. The margin is gone:
  the edge now covers the two outermost points of the snapshot, which are the edge of the row and
  where nothing is drawn.


## 1.3.3 — October 11, 2026

**Three row-drag bugs**, all reported with their measurements.

- **The shadow follows the cursor.** It was only moved from `validateDrop`, which AppKit calls not
  on every movement but only when the proposed destination changes — five times over a 95-point
  drag, hence jumps of 11 to 24 points. The table is now instantiated from a subclass that
  overrides `draggingUpdated:`, called on every movement. This is the library's **first call to
  `super`**, and it is mandatory: super is what computes the proposed row, draws the insertion line
  and calls `validateDrop`. If the subclass can't be created, the table falls back to the original
  class and the shadow advances in jumps, as before.
- **The insertion line no longer crosses the shadow.** AppKit adds its destination view AFTER the
  shadow and brings it back to the front on every update: the order of the subviews can't win. The
  shadow's layer now carries a high `zPosition`, which decides the drawing order whatever happens.
- **The line goes to the nearest row edge.** Retargeting a drop “on” a row as a drop “above” the
  same row sent the line back to the top edge as soon as you entered the lower half, then to the
  next edge when AppKit proposed “above” again: a back-and-forth at every row crossed.

The three workarounds the buyer had written — subclass, `zPosition` and retargeting — become
unnecessary: the library carries them.

The demo's Table page lets you see it: row dragging is active there.


## 1.3.2 — October 11, 2026

**The text of a column with a subtitle was truncated**, whatever the column's width.

- **The cause**: a cell is built against a placeholder width of 120 points, then AppKit resizes it
  to the actual column. What you put in it stretches only if it carries a resizing mask — the
  label, the gauge and the menu had one from the start, the box that stacks the title and the
  subtitle didn't. It therefore stayed 116 points wide, or 96 with an icon, in a 400-point column,
  and a reload changed nothing since a new cell came out the same.
- **Fixed**: the box follows the cell in width and height, the two fields follow the box in width
  and stay pinned to the top. Nothing left to do on the caller's side — no mask set by hand in
  `didAddRowView`, no redo after `ReloadRow`.
- The demo's Table page shows it: its subtitle column resizes, and the text now follows the edge
  you drag.
- Nothing else changes: no signature, no other behavior.

Reported, measured and worked around by the same buyer as 1.3.1 — widths and masks recorded cell
by cell, which left only the three missing masks to set.


## 1.3.1 — October 9, 2026

**Fix for a 1.3.0 crash.** Selecting a row whose icon is a `Picture` crashed a **built**
application — never under the IDE. Any application that uses 1.3.0's row images must be rebuilt
with this version.

- **The cause**: `Picture.CopyOSHandle(MacNSImage)` returns an **autoreleased** object, despite the
  “Copy” in its name. The library released it after setting it, believing it had become the owner:
  an over-release. Since the view retained the image, the display stayed correct; it was when the
  pool drained that the image died under the view that still pointed to it, and the crash came at
  the next refresh — `EXC_BAD_ACCESS` in `objc_release`, called from `objc_autoreleasePoolPop`,
  without a single Xojo image on the stack.
- **Fixed in the three places**: the two sidebars, the table and the outline, and
  `NativeButton.SetPicture` — where the same belief had been sleeping since 1.1.0 without showing,
  for lack of ever being called in a built application. That is where it had been copied from.
- **The 62nd trap**, with its proof: a handle returned by the Xojo framework is READY, and the
  Objective-C “copy” convention doesn't apply to it.
- Nothing else changes: no signature, no visible behavior.

Thanks to the buyer who reported it with his call stack and his table of cases — the table isolated
the variable, and the stack gave the proof.


## 1.3.0 — October 8, 2026

An **image of your own** as a row icon, where only an SF symbol was accepted — in the two
sidebars, in the table and in the outline. Everything is additive.

- **`NativeTableView.SetRowImage(row, image)`** and **`NativeOutlineView.SetNodeImage(node, image)`**
  set a `Picture` at the start of the first column; `Nil` removes it.
- **`NativeSidebar.Add(title, image)`** adds an entry whose icon is an image, and
  **`SetImage(index, image)`** sets it on an existing entry. The hierarchical sidebar has
  **`SetImage(section, item, image)`**.
- **AS PERSISTENT AS A SYMBOL**, which was the request: the image lives in the model and is reread
  every time a cell is built. It therefore survives reload, sort, moving a row, collapsing a
  section and scrolling.
- **Image and symbol are mutually exclusive**: setting one clears the other, so there are never two
  icons to choose between. An image isn't tinted — `contentTintColor` applies only to a symbol and
  would repaint a thumbnail as a flat color — and it is scaled down proportionally, never up.
- **A view leak fixed in the two sidebars.** The cells, their labels, their icons, the badges and
  the row views were allocated without being released: this leaked on every cell construction,
  hence on every reload and every time a row became visible again. Nine objects per cell at most.
  It is the fix made in the table in September, which hadn't been carried over here — and it was
  becoming costly with images.
- The demo shows it: a switch on the Table and Outline pages, and the hierarchical sidebar's disk
  now carries an image made in code.
- 102 classes, 804 public methods, 61 documented traps.


## 1.2.1 — October 6, 2026

A control fix, and the trap that went with it. **Nothing to change in projects that use the
library**, unless you want to gray out an icon button.

- **`NativeIconButtonControl` follows `Enabled`.** The control hosts an `NSButton`; `Enabled`
  belongs to `DesktopCanvas`, which a subclass can't override, and AppKit doesn't propagate it to
  subviews. The canvas therefore turned itself off while the button stayed drawn as active — and,
  since it is on top, it kept receiving clicks. Now the button follows `Enabled` at the next draw,
  a click is refused as soon as the control is off, without waiting for any draw, and
  **`SetEnabled`** does both on the spot.
- **The demo shows it**: the Icon button page of the Placeable controls gains an `Enabled` switch,
  next to those for the symbol and the bezel.
- **One more measured trap**, with its note: the twelve other hosted controls have the same
  blind spot, with no visible consequence for those that only display.
- 102 classes, 799 public methods, 61 documented traps.


## 1.2.0 — October 6, 2026

A sidebar release, born from a forum comment. **Everything is additive**: `SelectionChanged`
doesn't change, no existing program needs rewriting.

- **`NativeSidebarItem`**: a row's handle — `Tag`, `Title`, `Section`, `Index`, `Page`,
  `IsValid`. The link to the sidebar is weak: keeping handles doesn't keep a closed window alive.
- **`SelectedItem(item, page, title)` event** on both sidebars, next to `SelectionChanged`.
- **Tags.** Without one, a program recognizes a row by its title, which is translated, or by its
  page number, which moves as soon as a row is inserted above. `AddItem` takes a tag and
  `LastItem` returns the handle; the flat sidebar has `SetTag` and `TagAt`, set separately — an
  optional tag on `Add` would have made every three-argument call ambiguous.
- **Collapsing sections from code**: `CollapseSection`, `ExpandSection`, `SectionExpanded`, and
  `AddSection(title, collapsed)` to start closed. Along the way, `ItemAt`, `CurrentItem` and
  `SelectPage`.
- **State survives closing**: `AutosaveName` entrusts it to AppKit; `SaveState` and `RestoreState`
  return it as JSON, to store in a preference or attach to a document.
- **Two more measured traps**: changing a procedure into a function breaks all its calls, Xojo
  refusing to ignore a returned value; and an `NSOutlineView`'s autosave restores *during*
  `reloadData` — set after the rows are loaded, it records faithfully without ever restoring.
- Not there yet, and requested: a section nested in a section.
- 102 classes, 798 public methods, 60 documented traps.


## 1.1.1 — September 18, 2026

A fix to the demo application. **The library is unchanged**: nothing to update in the projects that
use it.

- **Every setting in the Placeable controls window displayed `^`** instead of its result —
  “controlSize = Small”, for example. Four of the demo's constants had been truncated since
  1.0.0; the main one, used by every setting, was cut down to its first character.
- A second “Buttons” header appeared above the icon button.
- The sidebar footer announced twenty-seven controls instead of twenty-eight.


## 1.1.0 — September 17, 2026

- **`NativeIconButtonControl`**: an icon button you drop in the IDE, the 28th placeable control. SF
  symbol, icon position, icon hugging the title, bezel and template in the inspector; file image
  or `Picture` through code.
- **`NativeButton`**: `ImagePosition` and `ImageHugsTitle`, with AppKit's nine positions, plus
  `SetImage` and `SetPicture`.
- **Two more measured traps**: Xojo clears an inherited button's image on every pass — hence a
  hosted control rather than inheritance; and an `Above` icon pushes the title out of the frame
  with the `Push` bezel.
- 101 classes, 774 public methods, 58 documented traps.

## 1.0.0 — September 16, 2026

First distributed version.

- **100 classes**, including 27 controls to drop in the IDE.
- **macOS 27**: menu image visibility (`preferredImageVisibility`) and interactive glass effect
  (`effectIsInteractive`), both inert on an earlier system.
- **Row dragging** in tables and outlines, with a Numbers-style shadow: the original row stays in
  place and selected, a copy follows the cursor.
- **Text fields** placed in group frames in the demo: under macOS 27 the light window background is
  pure white, and a field placed directly on the window could no longer be told apart.
- Developer reference in French and English, **56 documented** traps.
