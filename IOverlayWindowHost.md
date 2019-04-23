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
## HitTest
`bool IOverlayWindowHost.HitTest(Point dragPoint)`

Determines whether the given screen coordinates are part of the `IOverlayWindowHost` window or not.

## ShowOverlayWindow
`IOverlayWindow IOverlayWindowHost.ShowOverlayWindow(LayoutFloatingWindowControl dragWin)`

Is invoked by the [DragService](DragService) of a [LayoutAnchorableFloatingWindowControl (LayoutAnchorableFloatingWindowControl) to actually show the [OverlayWindow](OverlayWindow) for a given [LayoutFloatingWindowControl](LayoutFloatingWindowControl) on an `IOverlayWindowHost` (where the `IOverlayWindowHost` is the drop target and the [LayoutFloatingWindowControl](LayoutFloatingWindowControl) the dragged item).

## HideOverlayWindow
`void IOverlayWindowHost.HideOverlayWindow()`

Is invoked by the [DragService](DragService) of a [LayoutAnchorableFloatingWindowControl (LayoutAnchorableFloatingWindowControl) to hide the [OverlayWindow](OverlayWindow) for this `IOverlayWindowHost`.

## GetDropAreas
`IEnumerable<IDropArea> IOverlayWindowHost.GetDropAreas(LayoutFloatingWindowControl dragWin)`

Is invoked by the [DragService](DragService) of a [LayoutAnchorableFloatingWindowControl (LayoutAnchorableFloatingWindowControl) to find and show all overlay buttons for a [LayoutAnchorableFloatingWindowControl (LayoutAnchorableFloatingWindowControl) when it is dragged over an [OverlayWindow](OverlayWindow).


* See `IOverlayWindowHost` implementation in
    * [DockingManager](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/DockingManager.cs)
    * [LayoutAnchorableFloatingWindowControl](LayoutAnchorableFloatingWindowControl)
