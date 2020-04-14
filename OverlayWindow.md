The `OverlayWindow` class implements [IOverlayWindow](IOverlayWindow) and is used to visualize **floating** docking buttons in AvalonDock.

The Screenshots on this page show the docking buttons in various scenarios of the:

* Derives from [System.Windows.Window](https://docs.microsoft.com/en-us/dotnet/api/system.windows.window)
* [OverlayWindow (Class Diagram)](Window-Class-Diagram)
* [OverlayWindow (Class Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/OverlayWindow.cs) [IOverlayWindow](IOverlayWindow)
* [OverlayWindow (Visual Definition)](https://github.com/Dirkster99/AvalonDock/blob/b567265c48b54a3abe6352d4f29b8ca6289c3e54/source/Components/Xceed.Wpf.AvalonDock/Themes/generic.xaml)

in AvalonDock.

# Visual Tree of OverlayWindow

* **PART_DropTargetsContainer** (<a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.canvas?view=netframework-4.5.2">Canvas</a>)
   * **<a href="#PART_PreviewBox">PART_PreviewBox</a>** (<a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.shapes.path?view=netframework-4.5.2">Path</a>)
   * **<a href="#PART_DockingManagerDropTargets">PART_DockingManagerDropTargets</a>** (<a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.grid?view=netframework-4.5.2">Grid</a>)
   * **<a href="#PART_AnchorablePaneDropTargets">PART_AnchorablePaneDropTargets</a>** (<a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.grid?view=netframework-4.5.2">Grid</a>)
   * **<a href="#PART_DocumentPaneDropTargets">PART_DocumentPaneDropTargets</a>** (<a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.grid?view=netframework-4.5.2">Grid</a>)
   * **<a href="#PART_DocumentPaneFullDropTargets">PART_DocumentPaneFullDropTargets</a>**  (<a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.grid?view=netframework-4.5.2">Grid</a>)

* Invoke [OverlayWindow.EnableDropTargets()](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/OverlayWindow.cs) to turn visibility of the OverlayWindow **ON**
* Invoke [OverlayWindow.HideDropTargets()](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/OverlayWindow.cs) to turn visibility of the OverlayWindow **OFF**

* See [IOverlayWindowHost](IOverlayWindowHost) implementation in
    * [DockingManager](DockingManager)
    * [See LayoutAnchorableFloatingWindowControl](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/AvalonDock/Controls/LayoutAnchorableFloatingWindowControl.cs)

# Source Images

The definition of the OverlayWindow control includes the bitmap images listed further below for the Generic theme.

![Document Dock Button Visual](https://github.com/Dirkster99/Docu/blob/master/AvalonDock/Classes/DocumentDocButtons_Visual.png)

![ToolWindow Dock Button Visual](https://github.com/Dirkster99/Docu/blob/master/AvalonDock/Classes/TW_DockButtons_1_Visual.png)
![ToolWindow Dock Button Visual](https://github.com/Dirkster99/Docu/blob/master/AvalonDock/Classes/TW_DockButtons_2_Visual.png)

Project Source folder: <a href="https://github.com/Dirkster99/AvalonDock/tree/master/source/Components/AvalonDock/Themes/Generic/Images/">source/Components/AvalonDock/Themes/Generic/Images/</a>

|Name                        |Image                               |
|----------------------------|------------------------------------|
| DockPane.PNG               |![DockPane.PNG](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/DockPane.PNG)                               |
| DockPaneEmpty.png          |![DockPaneEmpty.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/DockPaneEmpty.png)                     |
| DockBottom.PNG             |![DockBottom.PNG](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/DockBottom.PNG)                           |
| DockLeft.PNG               |![DockLeft.PNG](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/DockLeft.PNG)                               |
| DockRight.PNG              |![DockRight.PNG](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/DockRight.PNG)                             |
| DockTop.PNG                |![DockTop.PNG](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/DockTop.PNG)                                 |
| InnerDockDocPaneBottom.png |![InnerDockDocPaneBottom.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/InnerDockDocPaneBottom.png)   |
| InnerDockDocPaneLeft.png   |![InnerDockDocPaneLeft.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/InnerDockDocPaneLeft.png)       |
| InnerDockDocPaneRight.png  |![InnerDockDocPaneRight.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/InnerDockDocPaneRight.png)     |
| InnerDockDocPaneTop.png    |![InnerDockDocPaneTop.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/InnerDockDocPaneTop.png)         |
| InnerDockPaneBottom.png    |![InnerDockPaneBottom.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/InnerDockPaneBottom.png)         |
| InnerDockPaneInside.png    |![InnerDockPaneInside.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/InnerDockPaneInside.png)         |
| InnerDockPaneLeft.png      |![InnerDockPaneLeft.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/InnerDockPaneLeft.png)             |
| InnerDockPaneRight.png     |![InnerDockPaneRight.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/InnerDockPaneRight.png)           |
| InnerDockPaneTop.png       |![InnerDockPaneTop.png](https://raw.githubusercontent.com/Dirkster99/AvalonDock/master/source/Components/AvalonDock/Themes/Generic/Images/InnerDockPaneTop.png)               |

# Visual Parts

<h2><a name="PART_PreviewBox">PART_PreviewBox</a></h2>

Is the drop target rectangle that is displayed before a document or tool window is dropped into a drop target location.

![DockDocument.png](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Dark/DockDocument.png)

![DockToolWindow.png](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Dark/DockToolWindow.png)


<h2><a name="PART_DockingManagerDropTargets">PART_DockingManagerDropTargets</h2>

Outmost outter 4 overlay buttons that are displayed at border of MainWindow
when user drags tool window over another tool window or document and the
AvalonDock air space contains additional document(s) and tool windows (s).
See also [[DockingManagerDropTarget]] control.

![PART_DockingManagerDropTargets](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/PART_DockingManagerDropTargets_1.png)

![PART_DockingManagerDropTargets](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/PART_DockingManagerDropTargets_2.png)

<h2><a name="PART_AnchorablePaneDropTargets">PART_AnchorablePaneDropTargets</h2>

Is displayed as center cross with a max of 5 buttons when a toolwindow is
dragged over another tool window. See also [AnchorablePaneDropTarget](https://github.com/Dirkster99/AvalonDock/wiki/AnchorablePaneDropTarget) control.

![PART_AnchorablePaneDropTargets](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/PART_AnchorablePaneDropTargets.png)

<h2><a name="PART_DocumentPaneDropTargets">PART_DocumentPaneDropTargets</h2>

Is displayed as center cross (see red buttons in screenshot) when documents are dragged over the document container.
See also [[DocumentPaneDropTarget]].

![PART_DocumentPaneDropTargets](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/PART_DocumentPaneDropTargets.png)

<h2><a name="PART_DocumentPaneFullDropTargets">PART_DocumentPaneFullDropTargets</h2>

Is displayed as center cross (see red buttons in screenshot) when ToolWindows are dragged over the document container.

![PART_DocumentPaneFullDropTargets](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/PART_DocumentPaneFullDropTargets.png)

# Methods
## Public Methods

### DragDrop
The **DragDrop** method is invoked by the [[DragService]] of a [[LayoutFloatingWindowControl]],
if a drag & drop operation is completed to display the [[LayoutFloatingWindowControl]] in a
new docking position.
```C#
void IOverlayWindow.DragDrop( IDropTarget target )
```