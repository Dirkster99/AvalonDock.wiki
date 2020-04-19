* Derives from [[LayoutFloatingWindowControl]]
* [LayoutDocumentFloatingWindowControl (Class Diagram)](Window-Class-Diagram)
* [LayoutDocumentFloatingWindowControl (Class Definition)](https://github.com/Dirkster99/AvalonDock/blob/b6b8248cad226bc264855cdbd7e27b9c34303d71/source/Components/Xceed.Wpf.AvalonDock/Controls/LayoutDocumentFloatingWindowControl.cs)
* [LayoutDocumentFloatingWindowControl (Visual Definition)](https://github.com/Dirkster99/AvalonDock/blob/b567265c48b54a3abe6352d4f29b8ca6289c3e54/source/Components/Xceed.Wpf.AvalonDock/Themes/generic.xaml)

The `LayoutDocumentFloatingWindowControl` class implements the visual part of **floating** documents in AvalonDock.

| Model                               | Control                               |
| :---                                | :---                                  |
| [[LayoutDocumentFloatingWindow]]    | LayoutDocumentFloatingWindowControl   |

The Screenshot on this page shows a colored representation of a LayoutDocumentFloatingWindowControl:
![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutDocumentFloatingWindowControl.png)

![https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Classes/LayoutDocumentFloatingWindowControl.PNG](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Classes/LayoutDocumentFloatingWindowControl.PNG)

# Properties

**Inherited from [[LayoutFloatingWindowControl]]**
| Name                                | Description                                                                     |
| :---                                | :---                                                                            |
| ContentMinHeight                    | The MinHeight of the content of the window, will be 0 until the window has been rendered, or if the MinHeight is unset for the content. |
| ContentMinWidth                     | The MinWidth of the content of the window, will be 0 until the window has been rendered, or if the MinWidth is unset for the content. |
| TotalMargin                         | The total margin (including window chrome and title bar). The margin is queried from the visual tree the first time it is rendered, zero until the first call of FilterMessage(WM_ACTIVATE).  |
| SetWindowSizeWhenOpened             | If true the MinHeight and MinWidth of the content will be used together with the margins to determine the initial size of the floating window. |

See also: [OverlayWindow control](OverlayWindow)
