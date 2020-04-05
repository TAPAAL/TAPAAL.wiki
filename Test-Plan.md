# Test Plan

P
* Drawing
  * Drawing of places, transitions, arc, transport arcs, inhibitor arcs and notes and undo - works
  * Two arcs with same source and target correctly triggers error - works
  * Making place shared - works
  * Making existing places shared i.e. multiple places in different components with same name - works
  * Dragging namelabels and undo - works
  * Automatic layout - works, but problems with zoom https://bugs.launchpad.net/tapaal/+bug/1870896
  * Increase and decrease spacing - works, but can break with extreme decreasing https://bugs.launchpad.net/tapaal/+bug/1870892
  * Adding and removing tokens - works
  * The menus for places, transitions and arcs - works, but adds an undo even without changes https://bugs.launchpad.net/tapaal/+bug/1870888

* File menu
  * Open - works
  * Save and save as - works, but shows all file endings on windows https://bugs.launchpad.net/tapaal/+bug/1870889
  * Import and export of PNML - something goes wrong in the new branch
  * Import and export of xml queries - seems to work
  * Export tikz - namelabels are placed wrong
  * Export PNG - works as expected
  * Export PostScript - untested don't know how to open it
  * Batch export - works, but suffers from same problem as export/import PNML
  * All exports should match their given file ending - this does not work on windows (same as save as)
  * Exit - works
