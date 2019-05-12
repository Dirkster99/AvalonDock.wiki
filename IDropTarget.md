* [IDropTarget (Class Diagram)](https://github.com/Dirkster99/AvalonDock/wiki/Drop-Target-Class-Diagram)
* [IDropTarget (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/IDropTarget.cs)

`internal interface IDropTarget`

# Properties

# Methods
## GetPreviewPath
`Geometry GetPreviewPath( OverlayWindow overlayWindow, LayoutFloatingWindow floatingWindow );`

## HitTest
`bool HitTest( Point dragPoint );`

## Drop
`void Drop( LayoutFloatingWindow floatingWindow );`

## DragEnter
`void DragEnter();`

## DragLeave
`void DragLeave();`
