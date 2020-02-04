- [AnchorablePaneDropTarget (Class Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/AnchorablePaneDropTarget.cs) : [DropTarget&lt;LayoutAnchorablePaneControl&gt;](DropTarget<T>)

The AnchorablePaneDropTarget class models a drop target on which a ([[LayoutAnchorableFloatingWindow]] can be dropped. Instances of this class are emitted by the:
- [[OverlayWindow]].IEnumerable&lt;IDropTarget&gt; IOverlayWindow.GetTargets()

method.

# Methods
## Public Methods
### GetPreviewPath
```C#
override Geometry GetPreviewPath(OverlayWindow overlayWindow,
                                 LayoutFloatingWindow floatingWindowModel)
```

## Protected Methods
### Drop
```C#
override void Drop( LayoutAnchorableFloatingWindow floatingWindow )
```
The drop method is executed when a [[LayoutAnchorableFloatingWindow]] is dropped on an instance that represents this drop area. The execution is realized via derived class/method in [DropTarget&lt;T&gt;.Drop()](DropTarget<T>#Drop).

See also [PART_AnchorablePaneDropTargets in OverlayWindow](https://github.com/Dirkster99/AvalonDock/wiki/OverlayWindow#PART_AnchorablePaneDropTargets)