- [LayoutPositionableGroup](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs) : [[LayoutPositionableGroup]]
- [LayoutElement (Diagram)](LayoutElement-Class-Diagram#LayoutGroupBase)

Represents an element in the layout model that can contain and organize multiple [[LayoutDocumentPane]] elements, which in turn contain [[LayoutDocument]] elements.

See also [[LayoutDocumentPaneGroupControl]].

### Properties
# Properties
| Property | Description |
| :---     | :---                                                                                 |
| Children | Gets the child elements. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| ChildrenCount | Gets the number of child elements. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| DockHeight | Gets or sets the initial height of the dock. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutDocumentPane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| DockMinHeight | Gets or sets the minimum dock height. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutDocumentPane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| DockMinWidth | Gets or sets the minimum dock width. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutDocumentPane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| DockWidth | Gets or sets the initial width of the dock. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutDocumentPane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| FloatingHeight | Gets or sets the initial height of floating windows. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutDocumentPane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| FloatingLeft | Gets the initial position of the left side of a floating window. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutDocumentPane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| FloatingTop | Gets the initial position of the topside of a floating window. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutDocumentPane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| FloatingWidth | Gets or sets the initial width of floating windows. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutDocumentPane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| IsMaximized | Gets whether the element is maximized. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutDocumentPane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| IsVisible | Gets whether the layout group is visible. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| Orientation | Gets or sets the orientation of the pane group. |
| Parent   | Gets or sets the parent container of the element. (Inherited from [[LayoutElement]]) |
| Root     | Gets or sets the root of the element. (Inherited from [[LayoutElement]])             |

### Events
| Event            | Description                                                                   |
| :---             | :---                                                                          |
| ChildrenCollectionChanged | Raised when the child collection changes. (Inherited from [[LayoutGroupBase]]) |
| ChildrenTreeChanged | Raised when the children tree changes. (Inherited from [[LayoutGroupBase]] |
| PropertyChanged  | Raised when a property has changed. (Inherited from [[LayoutElement]])        |
| PropertyChanging | Raised when a property is about to change. (Inherited from [[LayoutElement]]) |

### Methods
| Method | Description |
| --- | --- |
| ComputeVisibility | Determines whether an element is visible. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| GetSchema | Returns null. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| IndexOfChild | Returns the index of the specified child layout element. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| InsertChildAt | Inserts the specified child layout element at the specified index. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| MoveChild | Moves a child from an old index to a new index within a pane. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| ReadXml | Overridden. Reads serialized layout information using the specified XmlReader. |
| RemoveChild | Removes the specified child ILayoutElement. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| RemoveChildAt | Removes the child element at the specified index. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| ReplaceChild | Replaces a child ILayoutElement with a new one. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| ReplaceChildAt | Replaces the child element at the specified index with the specified element. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutDocumentPane>) |
| WriteXml | Overridden. Reads serialized layout information using the specified XmlWriter. |
