- [ILayoutElementWithVisibility (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/ILayoutElementWithVisibility.cs)
- [ILayoutElementWithVisibility (Interface Design)](ILayoutItem-(Interfaces))

The `public interface ILayoutElementWithVisibility` is used to compute the visibility of a layout object. This method is usually invoked to update the `bool IsVisible` property of the following classes:

- [[LayoutAnchorableFloatingWindow]]
- [[LayoutAnchorablePane]]
- [[LayoutAnchorablePaneGroup]]
- [[LayoutDocumentPane]]
- [[LayoutDocumentPaneGroup]]

## Methods
- void ComputeVisibility();