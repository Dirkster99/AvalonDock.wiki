- [DropTarget&lt;T&gt; (Class Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/DropTarget.cs) : [[IDropTarget]]
- [DropTarget&lt;T&gt; (Class Diagram)](Drop-Target-Class-Diagram)

The `abstract` DropTarget&lt;T&gt; base class is implemented by:
- [[AnchorablePaneDropTarget]]
- DockingManagerDropTarget
- DocumentPaneDropAsAnchorableTarget
- DocumentPaneDropTarget
- DockingPaneGroupDropTarget

# Properties
## Type
```C#
DropTargetType Type { get; }
```

# Methods
## GetPreviewPath
```C#
Geometry GetPreviewPath( OverlayWindow overlayWindow, LayoutFloatingWindow floatingWindow );
```

## HitTest
```C#
bool HitTest( Point dragPoint );`
```

## Drop
```C#
void Drop( LayoutFloatingWindow floatingWindow );`
```
Is invoked via [[DragService]] when a dragged `floatingWindow` ([[LayoutDocumentFloatingWindow]] or [[LayoutAnchorableFloatingWindow]]) is dropped into a docking position on another element.

The method invokes either `overrideable` Drop method of this abstract class (eg: [AnchorablePaneDropTarget.Drop()](AnchorablePaneDropTarget#Drop)):
- Drop([[LayoutAnchorableFloatingWindow]] fwAsAnchorable)
- Drop([[LayoutDocumentFloatingWindow]] fwAsDocument)

and updates the IsSelected and IsActive properties of `floatingWindow.Root.ActiveContent`.

## DragEnter
```C#
void DragEnter();`
```

## DragLeave
```C#
void DragLeave();`
```
