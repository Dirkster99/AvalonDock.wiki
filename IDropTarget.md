* [IDropTarget (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/IDropTarget.cs)
* [IDropTarget (Class Diagram)](https://github.com/Dirkster99/AvalonDock/wiki/Drop-Target-Class-Diagram)

`internal interface IDropTarget`

Is implemented by: [DropTarget&lt;T&gt;](DropTarget<T>)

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

## DragEnter
```C#
void DragEnter();`
```

## DragLeave
```C#
void DragLeave();`
```
