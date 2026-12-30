# tableview-deselect-below-rows

The table fills its clip view's height through the tile that
`-[NSTableView viewDidMoveToSuperview]` does (gnustep/libs-gui#1093), so
this patch needs a libs-gui with #1093.
