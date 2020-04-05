# Test Plan

Peter Tests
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
  * Zoom - seems to work, but can have an effect on other things
  * Scrolling - much better in the new branch especially with many objects 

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
  * Run with commandline argument - Does not work for me
* Side panel
  * Arrows - works, but would be nice with undo when using the arrows
  * Sort - works
  * Resizing - works a little weird for me on windows sometimes the global constant panel is the only one getting resized 
  * Queries panel
    * Multi verification - works
    * Verify - works
    * Edit - works
    * Remove - works
    * New - works
    * Undo - seems to work
  * Shared Places and Transitions panel
    * Add and remove shared place/transition - seems to work
    * New works
    * Rename - do not think this is working correctly
  * Glboal Constants
    * New - works
    * Edit - works
    * Remove - works 
    * Remove gives warning if constant is used - would maybe be nice if could just replace everywhere the constant is used
  * Components
    * Copy - works
    * Rename - works
    * Remove - works
    * New - works
    * Undo - works
* View menu
  * Check that everything is checked off correctly when switching between different workspaces - seems to work
  * Cycle grid - works, but maybe should be part of tab and not global?
* Tools 
  * Verify query - seems to work
  * Net statistics - seems to work
  * Batch Processing - seems to work
    * Export as spreadsheet - suffers from same problem as Save As.. on Windows
    * Skip, cancel, start - seems to work correctly
    * Options - seems to work (somebody who knows more than me should test these i guess)
  * Workflow analysis - seems to work (should also be verified)
    * Gives reasons why something is not a workflow net - works
    * Can differ between sound and strongly sound nets - works
  * Automatic Layout - seems to work correctly except for the zoom stuff
  * Remove timing information
    * Unchecks correctly in view menu - works
    * Removes age invariants - works
    * Keeps intervals - works (is this intended?)
  * Engine selection - works
    * verifying a query with a certain engine triggers dialog - works
    * Clear preferences clears all engine selection - works
    * Gives error if you choose a wrong engine - works
* Help 
  * All links work - works (FAQ is pretty outdated)