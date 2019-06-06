- [LayoutAnchorableFloatingWindowControl (Class Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/LayoutAnchorableFloatingWindowControl.cs#L31) :  
  [[LayoutFloatingWindow]], [[ILayoutElementWithVisibility]]

- [LayoutElement (Diagram)](LayoutElement-Class-Diagram#LayoutFloatingWindow)

| Model                          | Control                               |
| :---                           | :---                                  |
| LayoutAnchorableFloatingWindow | [[LayoutAnchorableFloatingWindowControl]] |

A `LayoutAnchorableFloatingWindow` represents a floating window that contains one or more
[[LayoutAnchorablePane]]s and/or [[LayoutAnchorablePaneGroup]]s, which in turn
contain one or more [[LayoutAnchorable]]s in the layout model.

A `LayoutAnchorableFloatingWindow` is usually displayed with a [[LayoutAnchorableFloatingWindowControl]] that can contain several anchorables (tool windows) in its content hosting area.

See also : [[LayoutDocumentFloatingWindow]]

<img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchoreables/07_TestCase.png" width="600" />

### Properties
| Property | Description |
| :---     | :---                                                                                 |
| Children | Overridden. Gets the children of the floating window. |
| ChildrenCount | Overridden. Gets the number of children. |
| IsSinglePane | Gets whether the floating window contains a single pane. |
| IsValid | Overridden. Gets whether the floating window is valid (whether RootPanel is null). |
| IsVisible | Gets if the element is visible. |
| Parent   | Gets or sets the parent container of the element. (Inherited from [[LayoutElement]]) |
| Root     | Gets or sets the root of the element. (Inherited from [[LayoutElement]])             |
| RootPanel | Gets or sets the root panel contained in the floating window. |
| SinglePane | Gets the pane contained in a floating window that contains only one pane. |

### Events
| Event            | Description                                                                   |
| :---             | :---                                                                          |
| IsVisibleChanged | Raised when IsVisible has changed. |
| PropertyChanged  | Raised when a property has changed. (Inherited from [[LayoutElement]])        |
| PropertyChanging | Raised when a property is about to change. (Inherited from [[LayoutElement]]) |

### Methods
| Method | Description |
| --- | --- |
| RemoveChild | Overridden. Removes the child element. |
| ReplaceChild | Overridden. Replaces a specified child element with a specified new element. |
