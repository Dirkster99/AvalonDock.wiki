- [DragService (Class Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/DragService.cs)

The `DragService` class in the [LayoutFloatingWindowControl](LayoutFloatingWindowControl) manages the drag & drop behavior when the user drags a document ([LayoutDocument](LayoutDocument)) or toolwindow ([LayoutAnchoreable](LayoutAnchoreable)) and drops it in an alternative position. This behavior is implemented via the [LayoutFloatingWindowControl](LayoutFloatingWindowControl) which can in turn contain other elements, such as:

- Tool Windows (Anchoreables)
  - [[LayoutAnchorablePaneGroup]]
  - [[LayoutAnchorablePane]]
  - [LayoutAnchorable](LayoutAnchorable)
- Documents
  - [[LayoutDocumentPaneGroup]]
  - [[LayoutDocumentPane]]
  - [LayoutDocument](LayoutDocument)

- See also
  - [LayoutFloatingWindowControl](LayoutFloatingWindowControl)
  - [IOverlayWindowHost](IOverlayWindowHost)
  - [IOverlayWindow](IOverlayWindow)

# Methods
## Public Methods

### Update Mouse Position
`public void UpdateMouseLocation( Point dragPosition )`

**TBD**

### Drop
`public void Drop( Point dropLocation, out bool dropHandled )`

The Drop method is executed when a [[LayoutAnchorable]] or [[LayoutDocument]] is dragged out of its current position and dropped into a new docking position.

## Internal Methods

### Abort
`internal void Abort()`

**TBD**