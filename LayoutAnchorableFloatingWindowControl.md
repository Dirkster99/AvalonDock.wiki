* <a href="https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/LayoutAnchorableFloatingWindowControl.cs">LayoutAnchorableFloatingWindowControl (Class Definition)</a> : [LayoutFloatingWindowControl](LayoutFloatingWindowControl)
* [LayoutAnchorableFloatingWindowControl (Class Diagram)](Window-Class-Diagram)
* <a href="https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Themes/generic.xaml">LayoutAnchorableFloatingWindowControl (Visual Definition)</a>

The `LayoutAnchorableFloatingWindowControl` class visualizes **floating** [[LayoutAnchorable]]s (toolwindows) in AvalonDock.

This class inherits from the **abstract** class [LayoutFloatingWindowControl](LayoutFloatingWindowControl) - which in turn inherits from **System.Windows.Window** and implements the [IOverlayWindowHost](IOverlayWindowHost) interface, and contains an instance of a [[DragService]] object to support drag & drop gestures.

| Model                              | Control                               |
| :---                               | :---                                  |
| [[LayoutAnchorableFloatingWindow]] | LayoutAnchorableFloatingWindowControl |

![https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Classes/LayoutAnchorableFloatingWindowControl_Visual.png](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Classes/LayoutAnchorableFloatingWindowControl_Visual.png)

# Parts
This section shows some essential parts of the LayoutAnchorableFloatingWindowControl with highlighting colors to visualize each item declared in the [Generics](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Themes/generic.xaml) style of AvalonDock.

<table border="0">
<tr>
<td><img width="300" src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchorableFloatingWindowControl/Untitled.png"></td>
<td><img width="200" src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchorableFloatingWindowControl/Untitled3.png"></td>
<td><img width="200" src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchorableFloatingWindowControl/Untitled2.png"></td>
<td><img width="200" src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchorableFloatingWindowControl/Untitled1.png"></td>
</tr>
</table>

See also: [OverlayWindow control](OverlayWindow)