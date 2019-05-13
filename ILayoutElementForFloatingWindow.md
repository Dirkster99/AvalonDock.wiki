- [ILayoutElementForFloatingWindow (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/ILayoutPositionableElement.cs)
- [ILayoutElement (Interface Design)](ILayoutItem-(Interfaces))

The `internal ILayoutElementForFloatingWindow` interface defines 4 coordinates and an IsMaximized property to model the properties of layout elements that can have a 2-D position, 2-D size, and may be maximized on the current screen.

The following interfaces and classes derive directly from `ILayoutElementForFloatingWindow`:
- [[ILayoutPositionableElement]]
- [[LayoutContent]]

This interface is directly or indirectly implemented by:
- [[LayoutAnchorable]]
- [[LayoutAnchorablePane]]
- [[LayoutAnchorablePaneGroup]]
- [[LayoutDocument]]
- [[LayoutDocumentPane]]
- [[LayoutDocumentPaneGroup]]
- [[LayoutPanel]]
- [LayoutPositionableGroup<T>](LayoutPositionableGroup)

## Properties

- `double` FloatingWidth  { get; set; }
- `double` FloatingHeight { get; set; }
- `double` FloatingLeft   { get; set; }
- `double` FloatingTop    { get; set; }
- `bool` IsMaximized      { get; set; }
