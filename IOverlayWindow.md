* [IOVerlayWindow (Class Diagram)](https://github.com/Dirkster99/AvalonDock/wiki/Window-Class-Diagram)
* [IOverlayWindow (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/IOverlayWindow.cs)

The [IOverlayWindow](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/IOverlayWindow.cs) interface is implemented by the [OverlayWindow (UI)](OverlayWindow) control to show [docking buttons](OverlayWindow#part_dockingmanagerdroptargets) and [drop areas](OverlayWindow#part_previewbox) when the user drags documents or tool windows to a new docking location.

# Methods
## Public Methods
### GetTargets
```C#
IEnumerable<IDropTarget> IOverlayWindow.GetTargets()
```

Gets all [[IDropTarget]] areas in which a given floating element can be dropped into this window. The emitted information is used to draw the preview elements to show each drop target and realize the drop itself when the drag operation ends at a given drop target.