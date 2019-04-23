* [IOverlayWindowHost (Class Diagram)](https://github.com/Dirkster99/AvalonDock/wiki/Window-Class-Diagram)
* [IOverlayWindowHost (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/IOverlayWindowHost.cs)

This interface is implemented by a class that can display an [OverlayWindow](OverlayWindow), which in turn is used to arrange the docking layout of a document or tool window in AvalonDock.

Consider the screenshot below. The `IOverlayWindowHost` is in this case the `DockingManager` and the Overlay Buttons are shown on the `DocumentsPane` withint the `DockingManager`.

![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Dark/DockDocument_1.png)

# Properties

## Manager
`DockingManager Manager { get; }`

Gets the DockingManager control that should be invoked to do the actual docking if docking into this `IOverlayWindowHost` should be performed.

# Methods

## GetDropAreas
`IEnumerable<IDropArea> IOverlayWindowHost.GetDropAreas(LayoutFloatingWindowControl dragWin)`

Is invoked by AvalonDock's DragService class to find and show all overlay buttons for a [LayoutAnchorableFloatingWindowControl (LayoutAnchorableFloatingWindowControl) when it is dragged over an [OverlayWindow](OverlayWindow).


* See `IOverlayWindowHost` implementation in
    * [DockingManager](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/DockingManager.cs)
    * [LayoutAnchorableFloatingWindowControl](LayoutAnchorableFloatingWindowControl)
