* Dependency Property of [[LayoutAnchorable]]

## Description
The boolean **CanDockAsTabbedDocument** property can be used to determine whether [LayoutAnchorables](LayoutAnchorable) and classes inheriting from it can be docked inside the documents pane or not. The following series of screenshots shows the expected behavior when this property is set to false:

The Docked as Tabbed Document docking menu item is dissabled:
![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/CanDockAsTabbedDocument/Untitled.png)

The DockingManager offers only docking buttons for the side dockings (left, top, right, bottom) if a [[LayoutAnchorable]] is dragged into the documents area (DocumentPane):
![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/CanDockAsTabbedDocument/Untitled1.png)

The DockingManager overs only docking buttons for the side dockings (left, top, right, bottom) or another LayoutAnchorable (tool window) if a [[LayoutAnchorable]] is dragged over another tool window (LayoutAnchorable):
![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/CanDockAsTabbedDocument/Untitled2.png)

## Configuration
There are many different ways to set the `CanDockAsTabbedDocument` property in a LayoutAnchorable to true. One way to do this is via a custom LayoutInitializer with the following code (see MLibTest client):

```C#
public bool BeforeInsertAnchorable(LayoutRoot layout,
                                   LayoutAnchorable anchorableToShow,
                                   ILayoutContainer destinationContainer)
{
    // AD wants to add the anchorable into destinationContainer
    // just for test provide a new anchorablepane 
    // if the pane is floating let the manager go ahead
    LayoutAnchorablePane destPane = destinationContainer as LayoutAnchorablePane;
    if (destinationContainer != null &&
        destinationContainer.FindParent<LayoutFloatingWindow>() != null)
        return false;

    var toolsPane = layout.Descendents().OfType<LayoutAnchorablePane>().FirstOrDefault(d => d.Name == "ToolsPane");
    if (toolsPane != null)
    {
        // do not allow this as Tabbed Document
        anchorableToShow.CanDockAsTabbedDocument = false;
        toolsPane.Children.Add(anchorableToShow);
        return true;
    }

    return false;
}
```