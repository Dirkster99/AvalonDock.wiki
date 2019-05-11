* <a href="https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Controls/LayoutAnchorableFloatingWindowControl.cs">LayoutAnchorableFloatingWindowControl (Class Definition)</a> : [LayoutFloatingWindowControl](LayoutFloatingWindowControl)
* [LayoutAnchorableFloatingWindowControl (Class Diagram)](Window-Class-Diagram)
* <a href="https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Themes/generic.xaml">LayoutAnchorableFloatingWindowControl (Visual Definition)</a>

The `LayoutAnchorableFloatingWindowControl` class visualizes **floating** [[LayoutAnchorable]]s (toolwindows) in AvalonDock.

This class inherits from the **abstract** class [LayoutFloatingWindowControl](LayoutFloatingWindowControl) - which in turn inherits from **System.Windows.Window** and implements the [IOverlayWindowHost](IOverlayWindowHost) interface, and contains an instance of a [[DragService]] object to support drag & drop gestures.

| Model                              | Control                               |
| :---                               | :---                                  |
| [[LayoutAnchorableFloatingWindow]] | LayoutAnchorableFloatingWindowControl |

![https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Classes/LayoutAnchorableFloatingWindowControl_Visual.png](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Classes/LayoutAnchorableFloatingWindowControl_Visual.png)

See also: [OverlayWindow control](OverlayWindow)