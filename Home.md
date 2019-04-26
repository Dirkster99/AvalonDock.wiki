This Wiki documents AvalonDock controls based on screenshots from their Generic User Interface (UI), as well, as class diagrams and pointers to source file definitions (see Navigation on right side of this page).

This information should be useful for implementing new features or finding and fixing bugs.

Additional feedback on corrections, additions, suggestions is always welcome.

# AvalonDock (docking window control)

AvalonDock provides a system that allow developers to create customizable layouts using a window docking system similar to what is found in many popular integrated development environments (IDEs).

AvalonDock adheres to an MVVM design. The Model is represented by the classes contained in the [AvalonDock.Layout](https://github.com/Dirkster99/AvalonDock/tree/master/source/Components/Xceed.Wpf.AvalonDock/Layout) namespace.
The classes, for example:
- LayoutAnchorable/LayoutDocument
- LayoutAnchorablePane/LayoutDocumentPane
- LayoutAnchorablePaneGroup/LayoutDocumentPaneGroup

in this namespace are the layout elements in a layout model that is used directly in XAML within a DockingManager to describe how the layout is composed.

[[https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/TestApp.png]]

Review the [XAML in each MainWindow](https://github.com/Dirkster99/AvalonDock/blob/master/source/MLibTest/MLibTest/MainWindow.xaml) of a demo applications folder to get a feel for how these views can be defined.

The view is represented by the classes contained in the [AvalonDock.Controls](https://github.com/Dirkster99/AvalonDock/tree/master/source/Components/Xceed.Wpf.AvalonDock/Controls) namespace; these classes are a set of stylizable controls that show the user controls. The names of the view controls typically end with **Control** and correspond to a layout model class (for example, LayoutAnchorableControl is the view control that corresponds to LayoutAnchorable, which is the model element).

The DockingManager, which is contained in the AvalonDock namespace, uses various classes (such as the LayoutItem and its derived classes) to perform the role of the ViewModel, preparing the model to be consumed by the view.

There is **only one logical tree**, which has the [DockingManager](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/DockingManager.cs) as its root. Even if a control is placed in a different window (i.e., an autohidden window or a floating window), it always belong to the same logical tree below the DockingManager.

### The DockingManager class

The [[DockingManager]] class is the core control of AvalonDock. Its Layout property contains the layout composition that is represented by the classes in the Xceed.Wpf.AvalonDock.Layout namespace. The class arranges the panes it contains and also handles auto-hide windows and floating windows (panes in turn contain, directly or indirectly, the two types of "content" elements, namely, LayoutAnchorable and LayoutDocument elements). The DockingManager class also handles saving and restoring layouts.

Among other properties, the class provides several **Template** properties (e.g., AnchorableTitleTemplate/DocumentTitleTemplate, AnchorableHeaderTemplate/DocumentHeaderTemplate, etc.) that allow designers and developers to specify the template for the elements contained in the layout.

