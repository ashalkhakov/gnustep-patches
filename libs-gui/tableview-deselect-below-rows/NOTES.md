# tableview-deselect-below-rows

`tableview-column-autoresizing-style` (gnustep/libs-gui#982) adds
`-[NSTableView viewDidMoveToSuperview]`. This patch moves the frame re-apply
from `-viewWillMoveToSuperview:` into that method instead of adding it, so it
applies after #982 and goes upstream on top of it.
