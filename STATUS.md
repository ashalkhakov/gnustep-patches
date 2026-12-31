# Status

What this repository carries, and what has gone upstream.  Each fix's
patch is its description: the commit message says what was wrong, what
changed and which test shows it.

When a pull request is merged (or upstream fixes the same thing another
way), the fix's directory is deleted and its row moves from **Carried** to
**Gone upstream**, in the same commit.  `Scripts/apply-patches.sh` skips a
patch that reverse-applies, so a release built before that pass still
works.

## Carried

100 fixes.  "Used by" names who needs it; "(none: …)" means no other
repository holds a copy of the patch, only this one.

| Fix | Project | Test | Pull request | Used by |
| --- | --- | --- | --- | --- |
| `autoreleased-return-value` | libobjc2 | test | [#426](https://github.com/gnustep/libobjc2/pull/426) closed unmerged | (none: ODataStore works around it) |
| `block-imp-stride` | libobjc2 | test | not sent (libobjc2 takes no code written with LLMs) | (none: FreeCoreData's relationship setters use it from here) |
| `arc4random-glibc` | libs-base | test | [#974](https://github.com/gnustep/libs-base/pull/974) closed unmerged: not for upstream; our use of it needs another approach | (none: every app built on the stack uses it from here, on glibc before 2.36 and on Windows; HomeRow's and UDCalc's shims are gone) |
| `framework-dll-install-build-dir` | tools-make | none (NOTES.md has the reproduction) | not sent yet | (none: UDCodeKit's Windows install uses it from here) |
| `keyed-archive-value-classes` | libs-base | test | not sent yet | (none: ORMKit's apps use it from here) |
| `nsdateformatter-settings` | libs-base | test | not sent yet; held: rfm's check in Tests/base/NSDateFormatter/general.m (#593) has a default formatter parse "24:00:00", which macOS's strict default refuses; to be asked first. Also open: on Windows (ICU 78.3) a lenient "MM" parse of "13" gives 2001-01-01 00:00:02, with or without it; ICU alone gives 00:00:00 | (none: ORMKit's apps use it from here) |
| `nsnumberformatter-settings` | libs-base | test | [#1009](https://github.com/gnustep/libs-base/pull/1009) | (none: ORMKit's apps use it from here) |
| `nscalendar-modern-api` | libs-base | test | split at rfm's request, each building on the one before: [#984](https://github.com/gnustep/libs-base/pull/984) merged as 86e89255b (2026-12-20), [#985](https://github.com/gnustep/libs-base/pull/985) merged as 54e1e1010 (2026-12-22), [#986](https://github.com/gnustep/libs-base/pull/986) merged as 171ccc2cf (2026-12-22), [#987](https://github.com/gnustep/libs-base/pull/987) merged as 788de20aa (2026-12-23), [#988](https://github.com/gnustep/libs-base/pull/988) merged as ffba6aac6 (2026-12-23); the 10.9 methods and searches, split into five more: making dates and components [#1001](https://github.com/gnustep/libs-base/pull/1001) merged as 7b9f4b7c3 (2026-12-27), start of day and comparison to a unit [#1008](https://github.com/gnustep/libs-base/pull/1008); weekends, the searches, enumeration and setting not sent yet | (none: LogBook uses it from here) |
| `popover-placement` | libs-gui | test | not sent yet | (none: UDCodeKit places its own child windows meanwhile) |
| `arraycontroller-arrange-eagerly` | libs-gui | test | not sent yet | (none: Logbook's LBEntityController will drop its workaround) |
| `tableview-prototype-copy` | libs-gui | test | not sent yet | (none: UDCodeKit's issues navigator is cell-based meanwhile) |
| `arraycontroller-selection-kvo` | libs-gui | test | not sent yet | (none: Logbook's LBEntityController will drop its workaround) |
| `tooltip-mouse-moved` | libs-gui | test | not sent yet | (none: UDCodeKit resets the flag itself) |
| `arraycontroller-remove-action` | libs-gui | test | not sent yet | (none: Logbook's Remove buttons use it from here) |
| `view-overlapping-siblings` | libs-gui | test | not sent yet | (none: UDCodeKit's jump-to-line box needs it, ashalkhakov/UDCodeKit#43) |
| `arraycontroller-decoded-defaults` | libs-gui | test | not sent yet | (none: Logbook's xib uses it from here) |
| `opengl-view-hidden` | libs-gui | test | not sent yet | (none: UDQuakeTools' GUI editor uses it from here; its workaround is gone) |
| `xib-runtime-attributes` | libs-gui | test | not sent yet | (none: every xib with runtime attributes uses it from here) |
| `xib-segment-image` | libs-gui | test | not sent yet | (none: UDCode's navigator bar uses it from here) |
| `xib-formatter-attributes` | libs-gui | test | not sent yet | (none: ORMKit's apps use it from here) |
| `popup-content-bindings` | libs-gui | test | not sent yet | (none: Logbook will use it from here; its LBObjectPopUpButton goes) |
| `alert-accessory-view` | libs-gui | test | not sent yet | (none: Logbook will use it from here; its ConnectPanel.xib can go) |
| `textview-insert-replacement-range` | libs-gui | test | not sent yet | (none: Logbook will use it from here; its #ifdef in LBSelfTest.m goes) |
| `last-window-closed` | libs-gui | test | not sent yet | (none: Logbook will use it from here; its terminate on the window's close can go) |
| `tableview-column-autoresizing-style` | libs-gui | test | [#982](https://github.com/gnustep/libs-gui/pull/982), rebased on #1093 (fed3e553c), where the two share `-viewDidMoveToSuperview`, with the review's fixes: `-setAutoresizesAllColumnsToFit:`, `-sizeToFit`, overflowing columns, the none style and columns given after placing | (none: FreeCoreData uses it from here) |
| `main-thread-gnu-source` | tools-xctest (danjboyd's fork) | build | [#84](https://github.com/danjboyd/tools-xctest/pull/84) | (none: the stack's xctest) |
| `xctest-libraries-in-order` | tools-xctest (danjboyd's fork) | build | [#85](https://github.com/danjboyd/tools-xctest/pull/85) | (none: the stack's xctest) |
| `host-debuggable` | tools-xctest (danjboyd's fork) | test | [#86](https://github.com/danjboyd/tools-xctest/pull/86) | (none: UDCode will use it from here) |
| `scrollview-autohide-reentrancy` | libs-gui | test | not sent yet | (none: UDCalc will use it from here; Gershwin needs its own copy, see NOTES.md) |
| `layoutmanager-sanity-checks` | libs-gui | test | not sent yet | (none: UDCodeKit uses it from here) |
| `layoutmanager-layout-to-point` | libs-gui | test | not sent yet | (none: UDCodeKit uses it from here) |
| `textfield-binding-placeholders` | libs-gui | test | not sent yet | (none: UDQuakeTools uses it from here) |
| `controller-entity-mode` | libs-gui | test | not sent yet (after `arraycontroller-arrange-eagerly`) | (none: Logbook's LBEntityController will drop its entity mode) |
| `quick-click-order` | libs-back | test | not sent yet | (none: UDCodeKit and UDQuakeTools use it from here) |
| `binding-to-many-mutation` | libs-gui | test | not sent yet | (none: UDQuakeTools uses it from here) |
| `controller-selection-markers` | libs-gui | test | not sent yet | (none: bound controls show AppKit's placeholders from here) |
| `window-close-keeps-controller` | libs-gui | test | [#1098](https://github.com/gnustep/libs-gui/pull/1098) | (none: UDQuakeTools' Quarry uses it from here) |
| `nsopen-windows-path` | libs-gui | test | not sent yet | (none: ORMDesigner on Windows uses it from here) |
| `document-legacy-forwards` | libs-gui | test | not sent yet | (none: ORMDesigner on Windows uses it from here) |
| `layoutmanager-should-set-line-fragment-rect` | libs-gui | test | not sent yet | (none: UDCode's diff editor will use it from here) |
| `textfield-binding-end-editing` | libs-gui | test | not sent yet | (none: XFormsKit's designer uses it from here) |
| `textview-field-editor-undo` | libs-gui | test | not sent yet | (none: XFormsKit's designer uses it from here) |
| `control-editing-undo` | libs-gui | test | not sent yet | (none: XFormsKit's and RDLKit's designers use it from here) |
| `controller-to-many-content` | libs-gui | test | not sent yet (after `controller-entity-mode`) | (none: Logbook adds records through it) |
| `controller-to-many-set` | libs-gui | test | not sent yet (after `controller-to-many-content`) | (none: Logbook filters records through it) |
| `controller-value-bindings` | libs-gui | test | not sent yet | (none: Logbook's pick lists bind their order through it) |
| `controller-fetch-sort-keys` | libs-gui | test | not sent yet (after `controller-entity-mode`) | (none: Logbook's pick lists fetch through it) |
| `objectcontroller-deferred-add` | libs-gui | test | not sent yet | (none: Logbook's self-test spins the run loop after Add) |
| `objectcontroller-when-can-add` | libs-gui | test | not sent yet (after `objectcontroller-deferred-add`) | (none: Add and Insert buttons bound to canAdd and canInsert use it from here) |
| `selection-equal-objects` | libs-gui | test | not sent yet | (none: Logbook's array controllers use it from here) |
| `selection-new-content` | libs-gui | test | not sent yet (after `selection-equal-objects`) | (none: Logbook's array controllers use it from here) |
| `popup-selected-object` | libs-gui | test | not sent yet (after `popup-content-bindings`) | (none: Logbook's pop-ups set their objects through it) |
| `font-family-names` | libs-gui | test | not sent yet | (none: RDLKit will use it from here) |
| `cairo-unhinted-metrics` | libs-back | test | not sent yet | (none: RDLKit will use it from here) |
| `cairo-screen-font-size` | libs-back | test | not sent yet | (none: RDLKit will use it from here) |
| `landscape-pdf-pages` | libs-gui and libs-back | test | not sent yet | (none: RDLKit will use it from here) |
| `layoutmanager-font-leading` | libs-gui | test | not sent yet | (none: RDLKit will use it from here) |
| `cairo-dash-lengths` | libs-back | test | not sent yet | (none: RDLKit will use it from here) |
| `modal-stop-from-timer` | libs-gui | test | not sent yet | (none: RDLKit will use it from here) |
| `pdf-ligature-text` | libs-back | test | not sent yet | (none: RDLKit will use it from here) |
| `scrollview-nib-document-origin` | libs-gui | test | not sent yet | (none: RDLKit will use it from here) |
| `splitview-set-position-bounds` | libs-gui | test | not sent yet | (none: RDLKit will use it from here) |
| `control-state-value-signed` | libs-gui | test | not sent yet | (none: RDLKit will use it from here) |
| `cairo-window-surface-termination` | libs-back | test | not sent yet | (none: RDLKit will use it from here) |
| `pasteboard-clear-contents` | libs-gui | test | not sent yet | (none: RDLKit will use it from here) |
| `window-sheet-api` | libs-gui | test | not sent yet | (none: RDLKit will use it from here) |
| `window-sheet-async` | libs-gui | test | not sent yet (after `window-sheet-api`) | (none: Logbook's and UDCode's sheets go on from here) |
| `combobox-typed-value` | libs-gui | test | not sent yet | (none: Logbook's currency fields use it from here) |
| `textfield-binding-nil-for-empty` | libs-gui | test | not sent yet | (none: Logbook's asset page uses it from here) |
| `colorspace-srgb` | libs-gui | test | not sent yet | (none: RDLKit will use it from here) |
| `cgrectunion-size` | libs-opal | none | [#71](https://github.com/gnustep/libs-opal/pull/71) | (none: XFormsKit uses it from here) |
| `freetype-advance-without-size` | libs-opal | test | [#72](https://github.com/gnustep/libs-opal/pull/72) | (none: XFormsKit uses it from here) |
| `windows-fontconfig-text` | libs-opal | none here (XFormsKit's SVG text tests on Windows) | not sent yet | (none: XFormsKit uses it from here) |
| `cfstring-overrelease` | libs-corebase | none | [#166](https://github.com/gnustep/libs-corebase/pull/166) | gnustep-build |
| `gsunicode-write-name` | libs-corebase | none (a compile error on Windows; the Windows stack build is the check) | not sent yet | (none: the Windows stack uses it from here) |
| `mingw-mode-t` | libdispatch | none (a header that does not compile on MinGW; the Windows stack build is the check) | not sent yet | (none: the Windows stack uses it from here) |
| `mingw-blocksruntime-name` | libdispatch | none (libdispatch.dll does not load on MinGW; the Windows stack check is the test) | not sent yet | (none: the Windows stack uses it from here) |
| `windows-listening-socket-read` | libdispatch | none (GCDWebServer's Windows smoke test is the check: it listens but never accepts without it) | not sent yet | (none: the Windows stack uses it from here) |
| `windows-walltime-timer` | libdispatch | test (`tests/dispatch_timer_wall.c`) | not sent yet | (none: WorkflowKit uses it from here) |
| `tablecolumn-binds-table` | libs-gui | test | not sent yet | (none: Logbook uses it from here) |
| `xib-custom-view-identifier` | libs-gui | test | not sent yet | (none: Logbook uses it from here) |
| `pdf-lent-image` | cairo | repro (`pdf-pad-win32.c`) | not sent yet (by hand) | (none: the Windows stack builds cairo with it) |
| `system-font-segoe-ui` | libs-back | test | not sent yet | (none: SimpleNotes uses it from here) |
| `win32-window-icon` | libs-back | test | not sent yet | (none: every Windows app uses it from here) |
| `win32-own-windows` | libs-back | test | not sent yet | (none: UDCode on Windows uses it from here) |
| `gpbs-auto-stop` | libs-back | test | not sent yet | (none: RDLKit's designer tests use it from here) |
| `headless-cairo` | libs-back | test | not sent yet | (none: LogBook's server will print labels with it from here) |
| `workspace-open-url-quietly` | libs-gui | test | not sent yet | (none: every app uses it from here) |
| `tableview-deselect-below-rows` | libs-gui | test | [#1100](https://github.com/gnustep/libs-gui/pull/1100) | (none: UDQuakeTools uses it from here) |
| `splitview-adjust-last-subview` | libs-gui | test | not sent yet | (none: FreeCoreData's ModelBuilder uses it from here) |
| `predicate-editor-criteria` | libs-gui | test | not sent yet | (none: FreeCoreData's ModelBuilder uses it from here) |
| `popup-button-state-image` | libs-gui | test | not sent yet | (none: every app with a pop-up from a nib uses it from here) |
| `supplemental-target` | libs-gui | test | not sent yet | (none: UDCode uses it from here) |
| `popup-menu-items` | libs-gui | test | not sent yet | (none: every app with a bound pop-up from a nib uses it from here) |
| `attribute-type-declared` | libs-gui | test | not sent yet | (none: Logbook's form host, with FreeCoreData, uses it from here) |
| `open-panel-sheet` | plugins-themes-WinUXTheme | none (`openpanel-sheet.m` is the reproduction) | not sent yet | (none: every Windows app on the stack uses it from here) |

## Sending

- At most about three pull requests open per project at a time, sent about
  an hour apart; the next goes when an earlier one is merged.
- Each is proven again on that day's master before it is sent: its test
  fails without it and its test directory passes with it.  libs-base runs
  GCC builds too (`gobjc` on Ubuntu 24.04, and the GCC 4.9.4 image), so a
  libs-base fix is proven in one of those as well, with valgrind's leak
  check (`--leak-check=full`) over its suites without and with it: no
  memory errors, and no lost block whose stack reaches the code it
  changes that was not lost before; a Windows or XML fix is also proven on Windows (MSYS2 CLANG64,
  whose libxml2 builds code that Ubuntu's 2.9 compiles out).
- Upstream commits end with "Patch done with help of AI." and carry no
  Claude trailer; the pull request's description is the commit message.
- The Pull request column gives the order where one fix needs another
  ("after …", "needs …").
- libobjc2 takes no code written with LLMs: `autoreleased-return-value`
  and `block-imp-stride` stay here.
- Gershwin takes pull requests against `dev` only (see `CLAUDE.md`).

## Found, not patched

- `-[NSScanner scanDouble:]` (so `-[NSString doubleValue]`) builds the
  value from at most 18 digits and then scales it by powers of ten, which
  is not correctly rounded: `2.2250738585072014e-308`, the smallest normal
  double, reads as 0, where `strtod` reads it exactly; an exponent beyond
  511 is refused. Handing the digits and the exponent to `strtod` (as
  `<digits>e<exponent>`, no decimal point, so no locale) would fix both.
- `+[NSData dataWithContentsOfURL:]` reads an http URL with
  `-resourceDataUsingCache: YES`, so a second read of the same URL answers
  the first one's bytes; macOS reads it again.
  `-dataWithContentsOfURL:options:NSDataReadingUncached error:` reads it
  afresh.
- `XMLStringCopy` (`Source/NSXMLPrivate.h`) allocates with `malloc` the
  strings libxml2 later frees with `xmlFree`: harmless while `xmlFree` is
  `free`, a corrupted heap for a program that calls `xmlMemSetup`.
  `xmlMalloc`/`xmlStrdup` would fix it.
- NSCalendarDate's `-description` never returns for |interval| ≥ about
  1e25, and a small date's `-hash` is its pointer, not NSDate's
  `(NSUInteger)interval`.
- An expression substituted for a `$variable` is wrapped as a constant, and
  an aggregate literal `{a, b}` parses as a constant array whose
  `-collection` raises; on macOS neither.
- A bound table's header click does not send its sort descriptors back to
  the controller.
- `GSXib5KeyedUnarchiver` warns "unknown border type: bezel" from
  `-decodeScrollViewFlagsForElement:` (and would for `groove` from
  `-decodeBorderTypeForElement:`); the border is right, the warning is
  spurious.
- `-[NSNib instantiateWithOwner:topLevelObjects:]` raises for a nil owner,
  which Cocoa accepts (to be checked against Cocoa with a compiled nib).

## Checked and not needed

| What | Where it belongs |
| --- | --- |
| `NSXMLDocument` drops a text node that is only whitespace | Apple's Foundation only: GNUstep reads all five cases correctly |
| `ibtool` aborts on three pieces of hand-written XIB markup | Xcode's `ibtool` only: GNUstep's `GSXib5KeyedUnarchiver` loads all three (an `id` on `<tableHeaderCell>`, a `<splitView>` with no `<holdingPriorities>`, a `<tableHeaderView>` with no reference) |

## Gone upstream

| Fix | Project | Pull request | Outcome |
| --- | --- | --- | --- |
| `addnamespace-duplicate-prefix-leak` | libs-base | [#838](https://github.com/gnustep/libs-base/pull/838) | merged as 85d1ada78 (2026-10-10) |
| `bplist-collections-by-identity` | libs-base | [#948](https://github.com/gnustep/libs-base/pull/948) | merged as d9af1bf45 (2026-12-14) |
| `bundle-load-and-return-error` | libs-base | [#811](https://github.com/gnustep/libs-base/pull/811) | merged as 4458f4925 (2026-10-09) |
| `calendardate-distant-years` | libs-base | [#980](https://github.com/gnustep/libs-base/pull/980) | merged as 2b28b693e (2026-12-18) |
| `collection-copy-is-shallow` | libs-base | [#975](https://github.com/gnustep/libs-base/pull/975) | merged as 4ab35196a (2026-12-17) |
| `compound-predicate-empty-format` | libs-base | [#928](https://github.com/gnustep/libs-base/pull/928) | merged as 0b7bde689 (2026-12-11) |
| `constant-expression-copy` | libs-base | [#812](https://github.com/gnustep/libs-base/pull/812) | merged as a4453aaf9 (2026-10-09) |
| `copied-attribute-doc-leak` | libs-base | [#973](https://github.com/gnustep/libs-base/pull/973) | merged as 52d5de005 (2026-12-17) |
| `decimal-divide-precision` | libs-base | [#999](https://github.com/gnustep/libs-base/pull/999) | merged as 05d359706 (2026-12-25) |
| `decimal-double-value` | libs-base | [#997](https://github.com/gnustep/libs-base/pull/997) | merged as 74df173c9 (2026-12-25) |
| `dateformatter-cell-behavior` | libs-base | [#813](https://github.com/gnustep/libs-base/pull/813) | merged as b7e4f0cc0 (2026-10-09) |
| `decimal-from-double` | libs-base | [#996](https://github.com/gnustep/libs-base/pull/996) | merged as 52e2a0a82 (2026-12-23) |
| `decimal-plain-notation` | libs-base | [#814](https://github.com/gnustep/libs-base/pull/814) | merged as 810b3e9e0 (2026-10-09) |
| `expression-binary-coding` | libs-base | [#815](https://github.com/gnustep/libs-base/pull/815) | merged as e18f0be0b (2026-10-10) |
| `expression-function-names` | libs-base | [#816](https://github.com/gnustep/libs-base/pull/816) | merged as da7c651be (2026-10-09) |
| `expression-self-type` | libs-base | [#810](https://github.com/gnustep/libs-base/pull/810) | merged as c788b6037 (2026-10-09) |
| `formatter-keyed-attributes` | libs-base | [#983](https://github.com/gnustep/libs-base/pull/983) | merged as 36943caf0 (2026-12-19) |
| `keyedarchiver-secure-coding` | libs-base | [#817](https://github.com/gnustep/libs-base/pull/817) | merged as d357cab9b (2026-10-09) |
| `keyedunarchiver-non-archive` | libs-base | [#818](https://github.com/gnustep/libs-base/pull/818) | merged as b7795023c (2026-10-09) |
| `kvo-nested-value-kept` | libs-base | [#982](https://github.com/gnustep/libs-base/pull/982) | merged as 39e8d8584 (2026-12-18) |
| `locale-currency-name` | libs-base | [#936](https://github.com/gnustep/libs-base/pull/936) | merged as c70625fff (2026-12-12) |
| `methodsignature-thread-race` | libs-base | [#977](https://github.com/gnustep/libs-base/pull/977) | merged as ecd5e54fb (2026-12-17) |
| `nonretained-value-identity` | libs-base | [#923](https://github.com/gnustep/libs-base/pull/923) | merged as f0bfe58a8 (2026-12-09) |
| `notificationqueue-unregister` | libs-base | not sent | fixed upstream independently, 649b3efbd ([#933](https://github.com/gnustep/libs-base/pull/933)) |
| `nsbundle-library-major-version` | libs-base | [#945](https://github.com/gnustep/libs-base/pull/945) | closed; rfm rewrote it with our test, d820bd397 (2026-12-14) |
| `nsbundle-windows-exe` | libs-base | [#964](https://github.com/gnustep/libs-base/pull/964) | merged as 4b3bda71d (2026-12-15) |
| `nsdate-equal-hash` | libs-base | [#978](https://github.com/gnustep/libs-base/pull/978) | merged as 0c90017db (2026-12-17) |
| `nsdate-small-date-tag` | libs-base | [#937](https://github.com/gnustep/libs-base/pull/937) | closed; rfm made the same change, d680f0b73 (2026-12-12) |
| `nsdate-tagged-roundtrip` | libs-base | [#981](https://github.com/gnustep/libs-base/pull/981) | merged as af9615d71 (2026-12-18) |
| `nstask-windows-gui-shown` | libs-base | [#965](https://github.com/gnustep/libs-base/pull/965) | merged as c2c2abdf5 (2026-12-16) |
| `nsxml-default-namespace-descendants` | libs-base | [#819](https://github.com/gnustep/libs-base/pull/819) | merged as bd71b3b28 (2026-10-10) |
| `nsxml-default-namespace` | libs-base | [#820](https://github.com/gnustep/libs-base/pull/820) | merged as fda167ad9 (2026-10-09) |
| `nsxml-placeholder-attributes` | libs-base | [#839](https://github.com/gnustep/libs-base/pull/839) | merged as d7cdfb0b0 (2026-10-11) |
| `nsxml-prefixed-descendants` | libs-base | [#821](https://github.com/gnustep/libs-base/pull/821) | merged as 3bd932794 (2026-10-11) |
| `nsxmlelement-addattribute-value-doc` | libs-base | [#822](https://github.com/gnustep/libs-base/pull/822) | merged as de027d06c (2026-10-10) |
| `nsxmlelement-attribute-private-doc` | libs-base | [#823](https://github.com/gnustep/libs-base/pull/823) | merged as d1498c152 (2026-10-11) |
| `nsxmlnode-attribute-prefix` | libs-base | [#824](https://github.com/gnustep/libs-base/pull/824) | merged as 2933c29ce (2026-10-10) |
| `nsxmlnode-string-value-escaping` | libs-base | [#825](https://github.com/gnustep/libs-base/pull/825) | merged as b51b6703e (2026-10-09) |
| `numberformatter-parse-decimal` | libs-base | [#944](https://github.com/gnustep/libs-base/pull/944) | merged as 6f7292c0f (2026-12-14) |
| `plist-read-binary` | libs-base | [#847](https://github.com/gnustep/libs-base/pull/847) | merged as fbfc2da33 (2026-10-13) |
| `plist-real-precision` | libs-base | [#998](https://github.com/gnustep/libs-base/pull/998) | merged as 26b152c3d (2026-12-23) |
| `predicate-aggregate-of-nil` | libs-base | [#939](https://github.com/gnustep/libs-base/pull/939) | merged as db07043af (2026-12-12) |
| `predicate-equality-options` | libs-base | [#826](https://github.com/gnustep/libs-base/pull/826) | merged as 441eabed5 (2026-10-09) |
| `predicate-format-expression-arguments` | libs-base | [#844](https://github.com/gnustep/libs-base/pull/844) | merged as 78a1bb235 (2026-10-14) |
| `predicate-format-nil-arguments` | libs-base | [#846](https://github.com/gnustep/libs-base/pull/846) | merged as e9ff11db4 (2026-10-14) |
| `predicate-like-wildcards` | libs-base | [#827](https://github.com/gnustep/libs-base/pull/827) | merged as 337ab07e1 (2026-10-09) |
| `predicate-matches-line-anchors` | libs-base | [#828](https://github.com/gnustep/libs-base/pull/828) | merged as edefd351f (2026-10-09) |
| `predicate-nil-constant-format` | libs-base | [#845](https://github.com/gnustep/libs-base/pull/845) | merged as e88c4a03d (2026-10-14) |
| `predicate-ordering-without-compare` | libs-base | [#946](https://github.com/gnustep/libs-base/pull/946) | merged as 7f80e67dd (2026-12-14) |
| `predicate-secure-coding` | libs-base | [#969](https://github.com/gnustep/libs-base/pull/969) | merged as d941b010c (2026-12-17) |
| `predicate-string-constant-format` | libs-base | [#951](https://github.com/gnustep/libs-base/pull/951) | merged as 05cc648a9 (2026-12-15) |
| `predicate-string-escapes` | libs-base | [#970](https://github.com/gnustep/libs-base/pull/970) | merged as 19f2f9419 (2026-12-16) |
| `predicate-string-ordering` | libs-base | [#971](https://github.com/gnustep/libs-base/pull/971) | merged as 4c196d41e (2026-12-16) |
| `predicate-subquery` | libs-base | [#829](https://github.com/gnustep/libs-base/pull/829) | merged as aac55d9c2 (2026-10-10) |
| `sax-handler-calloc` | libs-base | [#830](https://github.com/gnustep/libs-base/pull/830) | merged as 434b1f806 (2026-10-06) |
| `selector-and-fetch-expressions` | libs-base | [#843](https://github.com/gnustep/libs-base/pull/843) | merged as a588655c9 (2026-10-13) |
| `sortdescriptor-nil-first` | libs-base | [#831](https://github.com/gnustep/libs-base/pull/831) | merged as 29a6a7645 (2026-10-09) |
| `string-diacritic-insensitive-search` | libs-base | [#832](https://github.com/gnustep/libs-base/pull/832) | merged as 2f74d2edd (2026-10-10) |
| `subquery-of-nil` | libs-base | [#972](https://github.com/gnustep/libs-base/pull/972) | merged as f864e10d6 (2026-12-17) |
| `thread-exit-after-atexit` | libs-base | [#947](https://github.com/gnustep/libs-base/pull/947) | merged as c76cb0304 (2026-12-14) |
| `url-path-without-authority` | libs-base | [#950](https://github.com/gnustep/libs-base/pull/950) | merged as d6f982ad6 (2026-12-15) |
| `urlprotocol-multipart-body` | libs-base | [#833](https://github.com/gnustep/libs-base/pull/833) | merged as 2f1bf1861 (2026-10-07) |
| `urlprotocol-relative-redirect` | libs-base | [#834](https://github.com/gnustep/libs-base/pull/834) | merged as fd35e3a1d (2026-10-09) |
| `urlsession-lowercase-location` | libs-base | [#935](https://github.com/gnustep/libs-base/pull/935) | merged as e598bc6dc (2026-12-11) |
| `urlsession-task-state-signed` | libs-base | [#924](https://github.com/gnustep/libs-base/pull/924) | closed; rfm made the same change, 2e2c50165 (2026-12-09) |
| `urlsession-windows-write` | libs-base | [#967](https://github.com/gnustep/libs-base/pull/967) | merged as 98409964e (2026-12-16) |
| `uuid-compare` | libs-base | [#955](https://github.com/gnustep/libs-base/pull/955) | merged as c7e917bb2 (2026-12-15) |
| `uuid-secure-coding` | libs-base | [#926](https://github.com/gnustep/libs-base/pull/926) | merged as ed18c531b (2026-12-10) |
| `windows-near-far` | libs-base | [#961](https://github.com/gnustep/libs-base/pull/961) | merged as 1a90d3387 (2026-12-15) |
| `windows-pipe-available-data` | libs-base | [#962](https://github.com/gnustep/libs-base/pull/962) | merged as ef37550cd (2026-12-15) |
| `windows-precise-time` | libs-base | [#960](https://github.com/gnustep/libs-base/pull/960) | merged as 1469b2c39 (2026-12-15) |
| `windows-stdin-pipe` | libs-base | [#966](https://github.com/gnustep/libs-base/pull/966) | merged as 1313ed8eb (2026-12-16) |
| `xml-attributes-dictionary-strings` | libs-base | [#925](https://github.com/gnustep/libs-base/pull/925) | merged as 2eb17fa87 (2026-12-09) |
| `xml-detached-namespaces` | libs-base | [#959](https://github.com/gnustep/libs-base/pull/959) | merged as 408051a3d (2026-12-15) |
| `xml-remove-namespace-in-use` | libs-base | [#959](https://github.com/gnustep/libs-base/pull/959) | merged as 408051a3d (2026-12-15), with `xml-detached-namespaces` |
| `xml-set-namespaces-in-use` | libs-base | [#963](https://github.com/gnustep/libs-base/pull/963) | merged as 0ba358752 (2026-12-15) |
| `xml-sibling-namespaces` | libs-base | [#927](https://github.com/gnustep/libs-base/pull/927) | merged as 7ff1eebf9 (2026-12-11) |
| `xmlns-attribute` | libs-base | [#835](https://github.com/gnustep/libs-base/pull/835) | merged as 0d5151b0a (2026-10-10) |
| `stack-block-retain` | libobjc2 | [#427](https://github.com/gnustep/libobjc2/pull/427) | closed (no LLM-written code); fixed upstream independently, fd475057c |
| `action-sender-lifetime` | libs-gui | [#976](https://github.com/gnustep/libs-gui/pull/976) | withdrawn (2026-10-10): XFormsKit keeps retired controls alive until the event ends |
| `font-substitution-by-name` | libs-gui | [#1003](https://github.com/gnustep/libs-gui/pull/1003) | merged as e184de392 (2026-10-12) |
| `graphicscontext-backend-recursion` | libs-gui | [#978](https://github.com/gnustep/libs-gui/pull/978) | merged as 0a4322d38 (2026-10-18) |
| `gscstableau-removerow-use-after-free` | libs-gui | not sent | fixed upstream independently, 2db1f1802 |
| `pdf-print-operation` | libs-gui | [#979](https://github.com/gnustep/libs-gui/pull/979) | merged as 2c1f6a241 (2026-10-09) |
| `tableau-expression-lifetime-test` | libs-gui | [#980](https://github.com/gnustep/libs-gui/pull/980) | merged as 1615b4e4f (2026-10-09) |
| `tableview-bound-value-transform` | libs-gui | [#981](https://github.com/gnustep/libs-gui/pull/981) | merged as 1eb1f388b (2026-12-25) |
| `tracking-walk-retains-subviews` | libs-gui | [#983](https://github.com/gnustep/libs-gui/pull/983) | merged as a8bdf7400 (2026-10-11) |
| `xib-date-picker` | libs-gui | [#984](https://github.com/gnustep/libs-gui/pull/984) | merged as fdc5cfe83 (2026-10-13) |
| `collectionview-make-item` | libs-gui | [#1001](https://github.com/gnustep/libs-gui/pull/1001) | merged as bb17d6cd4 (2026-12-24) |
| `collectionview-flow-layout` | libs-gui | [#1002](https://github.com/gnustep/libs-gui/pull/1002) | merged as d64c28e28 (2026-12-24) |
| `textview-attachment-double-click` | libs-gui | [#1004](https://github.com/gnustep/libs-gui/pull/1004) | merged as b93b2e7eb (2026-12-26) |
| `tableview-prototype-identifier` | libs-gui | [#1005](https://github.com/gnustep/libs-gui/pull/1005) | merged as c787eade8 (2026-12-24) |
| `tableview-row-for-subview` | libs-gui | [#1091](https://github.com/gnustep/libs-gui/pull/1091) | merged as 15da708de (2026-12-25) |
| `tableview-view-at-column-placed` | libs-gui | [#1092](https://github.com/gnustep/libs-gui/pull/1092) | merged as 4011a909f (2026-12-26) |
| `splitview-set-position-did-resize` | libs-gui | [#1096](https://github.com/gnustep/libs-gui/pull/1096) | merged as d5fd0877c (2026-12-26) |
| `menu-update-delegate-once` | libs-gui | [#1099](https://github.com/gnustep/libs-gui/pull/1099) | merged as 87877667c (2026-12-27) |
| `buildtool-xcodebuild-settings` | libs-xcode | [#28](https://github.com/gnustep/libs-xcode/pull/28) | merged as 9ddd817 (2026-12-16) |
| `pbxcoder-read-only` | libs-xcode | [#29](https://github.com/gnustep/libs-xcode/pull/29) | merged as bbdb20b (2026-12-23) |
| `xcscheme` | libs-xcode | [#33](https://github.com/gnustep/libs-xcode/pull/33) | merged as 8bccf17 (2026-12-23) |
| `keep-nib-textfield-bezel` | gershwin-eau-theme | [#62](https://github.com/gershwin-desktop/gershwin-eau-theme/pull/62) | merged by the maintainer as #64, fd3f97730 (2026-10-08) |
| `nsalert-window-ownership` | gershwin-eau-theme | [#63](https://github.com/gershwin-desktop/gershwin-eau-theme/pull/63) | closed; `dev` fixed the same bug itself |

gnustep-build, which this repository replaced, still holds copies of
`tableview-selection-push`, `arraycontroller-selection-init` and
`eau-nsalert-window-ownership` (all upstream) in `Scripts/patches/`.
