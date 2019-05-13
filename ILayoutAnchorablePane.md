- [ILayoutAnchorablePane (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/ILayoutAnchorablePane.cs) : [[ILayoutPanelElement]], [[ILayoutPane]]
- [ILayoutAnchorablePane (Interface Design)](ILayoutItem-(Interfaces))

The **public** interface ILayoutAnchorablePane is derived from:
- [[ILayoutPanelElement]]
- [[ILayoutPane]]

The ILayoutAnchorablePane is implemented by from:
- [[LayoutAnchorablePane]]
- [[LayoutAnchorablePaneGroup]]
- [[LayoutAnchorablePaneGroupControl]]

The public ILayoutAnchorablePane interface can be used to:
- manipulate/browse the ``IEnumerable&lt;ILayoutElement&gt; Children`` collection of the layout object that implements this interface (via [[ILayoutPane]]) as well as
- determine whether the layout element is currently visible or not (via [[ILayoutPanelElement]])

This interface implements no properties or methods of its own.

See also [[ILayoutDocumentPane]]