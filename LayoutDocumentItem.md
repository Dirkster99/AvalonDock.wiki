
- [LayoutDocumentItem (Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/LayoutDocumentItem.cs) : [[LayoutItem]]
- [LayoutDocumentItem (Design)](LayoutItem-Class-Design)

| Model                             | Control                           | Wrapper
| :---                              | :---                              | :---
| [[LayoutDocument]]                | [[LayoutDocumentControl]]         | LayoutDocumentItem

Represents a document item contained in a docking manager.

The [[LayoutContent]]-derived elements in the layout contained in the [Layout](DockingManager#Properties) property of class DockingManager are associated with the corresponding [[LayoutItem]]-derived objects when the layout changes.

See:
- DockingManager.CreateDocumentLayoutItem(LayoutDocument contentToAttach)
- [DockingManager.GetLayoutItemFromModel](DockingManager#GetLayoutItemFromModel)
- [[LayoutAnchorableItem]]