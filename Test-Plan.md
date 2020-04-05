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