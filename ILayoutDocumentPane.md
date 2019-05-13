- [ILayoutDocumentPane (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/ILayoutDocumentPane.cs) : [[ILayoutPanelElement]], [[ILayoutPane]]
- [ILayoutDocumentPane (Interface Design)](ILayoutItem-(Interfaces))

The **public** interface ILayoutDocumentPane is derived from:
- [[ILayoutPanelElement]]
- [[ILayoutPane]]

The ILayoutDocumentPane is implemented by from:
- [[LayoutDocumentPane]]
- [[LayoutDocumentPaneGroup]]
- [[LayoutDocumentPaneGroupControl]]

The public ILayoutDocumentPane interface can be used to:
- manipulate/browse the ``IEnumerable&lt;ILayoutElement&gt; Children`` collection of the layout object that implements this interface (via [[ILayoutPane]]) as well as
- determine whether the layout element is currently visible or not (via [[ILayoutPanelElement]])

This interface implements no properties or methods of its own.

See also [[ILayoutAnchorablePane]]
