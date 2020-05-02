- [LayoutDocumentPaneControl (Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/LayoutDocumentPaneControl.cs) : [[TabControlEx]]
- [LayoutDocumentPaneControl (Class Diagram)](LayoutGridControl-Class-Diagram)

| Model                               | Control                               |
| :---                                | :---                                  |
| [[LayoutDocumentPane]]              | LayoutDocumentPaneControl             |

Implements the document container control with the
TabItem Header ([[LayoutDocumentTabItem]]) that contains the document titles
inside the [[DocumentPaneTabPanel]].

# Screenshot
![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutDocumentPaneControl.png)

![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutDocumentPaneControl_1.png)

![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutDocumentPaneControl_2.png)

# Properties

| Name           | Desription                                                                          |
| :---           | :---                                                                                |
| IsVirtualizing | Gets whether tabbed items are virtualized or not (inherited from [[TabControlEx]]). |
| Model          | Gets the model of this item as an [[ILayoutElement]]                                |

**See also** [[DocumentPaneTabPanel]]