- [LayoutAnchorablePaneGroup](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutAnchorablePaneGroup.cs) : [[LayoutPositionableGroup]]
- [LayoutElement (Diagram)](LayoutElement-Class-Diagram#LayoutGroupBase)

A `LayoutAnchorablePaneGroup` represents an element in the layout model that can contain and arrange multiple [[LayoutAnchorablePane]] elements in x or y directions, which in turn contain [[LayoutAnchorable]] elements.

This layout on a [[LayoutAnchorableFloatingWindow]] can, for example, be realized with a [tree like structure](https://github.com/Dirkster99/Docu/blob/master/AvalonDock/Wiki/LayoutAnchoreables/08_TestCase_AvalonDock.Layout.config) that contains multiple `LayoutAnchorablePaneGroup`s and their child elements.

<img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchoreables/08_TestCase.png" width="600"/>



| Model                           | Control                               |
| :---                            | :---                                  |
| LayoutAnchorablePaneGroup       | [[LayoutAnchorablePaneGroupControl]]  |

### Properties
| Property | Description |
| --- | --- |
| Children | Gets the child elements. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| ChildrenCount | Gets the number of child elements. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| DockHeight | Gets or sets the initial height of the dock. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutAnchorablePane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| DockMinHeight | Gets or sets the minimum dock height. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutAnchorablePane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| DockMinWidth | Gets or sets the minimum dock width. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutAnchorablePane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| DockWidth | Gets or sets the initial width of the dock. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutAnchorablePane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| FloatingHeight | Gets or sets the initial height of floating windows. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutAnchorablePane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| FloatingLeft | Gets the initial position of the left side of a floating window. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutAnchorablePane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| FloatingTop | Gets the initial position of the topside of a floating window. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutAnchorablePane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| FloatingWidth | Gets or sets the initial width of floating windows. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutAnchorablePane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| IsMaximized | Gets whether the element is maximized. (Inherited from [AvalonDock.Layout.LayoutPositionableGroup<ILayoutAnchorablePane>](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutPositionableGroup.cs)) |
| IsVisible | Gets whether the layout group is visible. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| Orientation | Gets or sets the orientation of the pane group. |
| Parent | Gets or sets the parent container of the element. (Inherited from AvalonDock.Layout.LayoutElement) |
| Root | Gets or sets the root of the element. (Inherited from AvalonDock.Layout.LayoutElement) |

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
| ComputeVisibility | Determines whether an element is visible. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| GetSchema | Returns null. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| IndexOfChild | Returns the index of the specified child layout element. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| InsertChildAt | Inserts the specified child layout element at the specified index. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| MoveChild | Moves a child from an old index to a new index within a pane (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| ReadXml | Overridden. Reads serialized layout information using the specified XmlReader. |
| RemoveChild | Removes the specified child ILayoutElement. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| RemoveChildAt | Removes the child element at the specified index. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| ReplaceChild | Replaces a child ILayoutElement with a new one. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| ReplaceChildAt | Replaces the child element at the specified index with the specified element. (Inherited from AvalonDock.Layout.LayoutGroup<ILayoutAnchorablePane>) |
| WriteXml | Overridden. Writes serialized layout information using the specified XmlWriter. |
