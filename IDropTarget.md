* [IDropTarget (Class Diagram)](https://github.com/Dirkster99/AvalonDock/wiki/Drop-Target-Class-Diagram)
* [IDropTarget (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/IDropTarget.cs)

`internal interface IDropTarget`

# Properties
## Type
```C#
DropTargetType Type { get; }
```

# Methods
## GetPreviewPath
```C#
Geometry GetPreviewPath( OverlayWindow overlayWindow, LayoutFloatingWindow floatingWindow );`
```

## HitTest
```C#
bool HitTest( Point dragPoint );`
```

## Drop
```C#
void Drop( LayoutFloatingWindow floatingWindow );`
```

## DragEnter
```C#
void DragEnter();`
```

## DragLeave
```C#
void DragLeave();`
```
