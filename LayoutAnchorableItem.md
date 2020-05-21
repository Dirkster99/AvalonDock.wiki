- [LayoutAnchorableItem (Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/LayoutAnchorableItem.cs) : [[LayoutItem]]
- [LayoutAnchorableItem (Design)](LayoutItem-Class-Design)

| Model                               | Control                             | Wrapper
| :---                                | :---                                | :---
| [[LayoutAnchorable]]                | [[LayoutAnchorableControl]]         | LayoutAnchorableItem

The [[LayoutContent]]-derived elements in the layout contained in the [Layout](DockingManager#Properties) property of class DockingManager are associated with the corresponding [[LayoutItem]]-derived objects when the layout changes.

See:
- DockingManager.CreateAnchorableLayoutItem(LayoutAnchorable contentToAttach)
- [DockingManager.GetLayoutItemFromModel](DockingManager#GetLayoutItemFromModel)
- [[LayoutDocumentItem]]
