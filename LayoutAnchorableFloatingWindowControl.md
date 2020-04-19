* <a href="https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/LayoutAnchorableFloatingWindowControl.cs">LayoutAnchorableFloatingWindowControl (Class Definition)</a> : [LayoutFloatingWindowControl](LayoutFloatingWindowControl)
* [LayoutAnchorableFloatingWindowControl (Class Diagram)](Window-Class-Diagram)
* <a href="https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Themes/generic.xaml">LayoutAnchorableFloatingWindowControl (Visual Definition)</a>

The `LayoutAnchorableFloatingWindowControl` class visualizes **floating** [[LayoutAnchorable]]s (toolwindows) in AvalonDock.

This class inherits from the **abstract** class [LayoutFloatingWindowControl](LayoutFloatingWindowControl) - which in turn inherits from **System.Windows.Window** and implements the [IOverlayWindowHost](IOverlayWindowHost) interface, and contains an instance of a [[DragService]] object to support drag & drop gestures.

| Model                              | Control                               |
| :---                               | :---                                  |
| [[LayoutAnchorableFloatingWindow]] | LayoutAnchorableFloatingWindowControl |

![https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Classes/LayoutAnchorableFloatingWindowControl_Visual.png](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Classes/LayoutAnchorableFloatingWindowControl_Visual.png)

# Visual Parts
This section shows essential parts of the `LayoutAnchorableFloatingWindowControl` by highlighting colors to visualize each item declared in the [Generics](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Themes/generic.xaml) style of AvalonDock.

<table border="0">
<tr>
<td><img width="300" src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchorableFloatingWindowControl/Untitled.png"></td>
<td><img width="200" src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchorableFloatingWindowControl/Untitled3.png"></td>
<td><img width="200" src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchorableFloatingWindowControl/Untitled2.png"></td>
<td><img width="200" src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchorableFloatingWindowControl/Untitled1.png"></td>
</tr>
</table>

## Not Maximized

- The **RED** Border highlights the LayoutAnchorableFloatingWindowControl

- The **GREEN** Border highlights the `DropDownControlArea` (which displays the title) with its ContextMenu

- The **YELLOW** Border highlights the DropDownButton that contains the same menu options as ContextMenu in the `DropDownControlArea`

- The **BLACK** Border highlights the Maximize button
- The **GRAY** Border highlights the Close button
- The **VIOLET** highlighting color indicates a [[LayoutAnchorableControl]] bound into the style with a `ContentPresenter` statement:  
  `<ContentPresenter Grid.Row="1" Content="{TemplateBinding Content}" />`

## Maximized

<img width="300" src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/LayoutAnchorableFloatingWindowControl/Maximized.png">

The **ORANGE** Border highlights the **Restore** button, which is shown instead of the **Maximize** button when the `LayoutAnchorableFloatingWindowControl` is maximized.

# Properties

**Inherited from [[LayoutFloatingWindowControl]]**
| Name                                | Description                                                                     |
| :---                                | :---                                                                            |
| ContentMinHeight                    | The MinHeight of the content of the window, will be 0 until the window has been rendered, or if the MinHeight is unset for the content. |
| ContentMinWidth                     | The MinWidth of the content of the window, will be 0 until the window has been rendered, or if the MinWidth is unset for the content. |
| TotalMargin                         | The total margin (including window chrome and title bar). The margin is queried from the visual tree the first time it is rendered, zero until the first call of FilterMessage(WM_ACTIVATE).  |
| SetWindowSizeWhenOpened             | If true the MinHeight and MinWidth of the content will be used together with the margins to determine the initial size of the floating window. |

See also: [OverlayWindow control](OverlayWindow)