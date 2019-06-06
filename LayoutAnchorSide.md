- [LayoutAnchorSide (Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutAnchorSide.cs) : [[LayoutGroup]]&lt;[[LayoutAnchorGroup]]&gt;
- [LayoutElement (Class Diagram)](LayoutElement-Class-Diagram#LayoutGroupBase)

Represents a side element (left, right, top, bottom) in AvalonDock's [visual root](DockingManager#Visual-Root-Properties) of the [DockingManager](DockingManager#Layout-Properties).

| Model                               | Control                               |
| :---                                | :---                                  |
|   LayoutAnchorSide                  | [[LayoutAnchorSideControl]]               |

### Properties
| Property | Description |
| --- | --- |
| Children | Gets the child elements. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| ChildrenCount | Gets the number of child elements. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| IsVisible | Gets whether the layout group is visible. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| Parent | Gets or sets the parent container of the element. (Inherited from AvalonDock.Layout.LayoutElement) |
| Root | Gets or sets the root of the element. (Inherited from AvalonDock.Layout.LayoutElement) |
| Side | Gets the AnchorSide. |

### Events
| Event | Description |
| --- | --- |
| ChildrenCollectionChanged | Raised when the child collection changes. (Inherited from AvalonDock.Layout.LayoutGroupBase) |
| ChildrenTreeChanged | Raised when the children tree changes. (Inherited from AvalonDock.Layout.LayoutGroupBase) |
| PropertyChanged | Raised when a property has changed. (Inherited from AvalonDock.Layout.LayoutElement) |
| PropertyChanging | Raised when a property is about to change. (Inherited from AvalonDock.Layout.LayoutElement) |

### Methods
| Method | Description |
| --- | --- |
| ComputeVisibility | Determines whether an element is visible. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| GetSchema | Returns null. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| IndexOfChild | Returns the index of the specified child layout element. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| InsertChildAt | Inserts the specified child layout element at the specified index. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| MoveChild | Moves a child from an old index to a new index within a pane (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| ReadXml | Reads serialized layout information using the specified XmlReader. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| RemoveChild | Removes the specified child ILayoutElement. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| RemoveChildAt | Removes the child element at the specified index. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| ReplaceChild | Replaces a child ILayoutElement with a new one. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| ReplaceChildAt | Replaces the child element at the specified index with the specified element. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
| WriteXml | Writes serialized layout information using the specified XmlWriter. (Inherited from [AvalonDock.Layout.LayoutGroup<LayoutAnchorGroup>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)) |
