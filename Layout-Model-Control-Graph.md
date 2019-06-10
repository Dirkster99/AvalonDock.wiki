The [[Home]] page of this Wiki states that AvalonDock works with a Layout Model Tree (Layout Classes) and a Viaual Tree (Control Classes). This page explains how this tree is created initially (or re-created whenever the [[DockingManager's]](DockingManager) LayoutRoot property is changed.

The image below shows 2 trees, a Visual Tree (in Red) and the corresponding Layout Model tree (in Blue). The initial layout model tree can be created in the [DockingManager's](DockingManager) `CoerceLayoutValue()` method which is invoked when the `Layout` dependency property is changed.

![initial layout model/control graph](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Graphs/AvalonDock_Control_Layout.png)