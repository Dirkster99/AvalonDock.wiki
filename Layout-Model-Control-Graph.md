The [[Home]] page of this Wiki states that AvalonDock works with a Layout Model Tree (Layout Classes) and a Viaual Tree (Control Classes). This page explains how these trees are created initially (or re-created whenever the [[DockingManager's]](DockingManager) LayoutRoot property is changed.

The image below shows 2 trees, a Visual Tree (in Red) and the corresponding Layout Model tree (in Blue). The initial layout model tree can be created in the [DockingManager.Layout](DockingManager) `CoerceLayoutValue()` method which is invoked when the `Layout` dependency property is changed.

![initial layout model/control graph](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Graphs/AvalonDock_Control_Layout.png)

```C#
protected virtual void OnLayoutChanged( LayoutRoot oldLayout, LayoutRoot newLayout )
```

The `OnLayoutChanged()` method of the [DockingManager.Layout](DockingManager) dependency property is invoked after the above `CoerceLayoutValue()` method and creates each corresponding control for a Layout Model by calling the CreateUIElementForModel() method which in turn calls the appropriate control constructor and returns the new control.

```C#
LayoutRootPanel = CreateUIElementForModel( Layout.RootPanel ) as LayoutPanelControl;
```

This means the `LayoutPanelControl(LayoutPanel model)` constructor is invoked and the model becomes a `private` member of the control. The creation of the visual tree is continued when the `UpdatedChildren()` method in the inherited [LayoutGridControl&lt;T&gt;](LayoutGridControls) class  is invoked (eg.: via `OnInitialized()`). The same mechanism is invoked for the creation of the [[LayoutDocumentPaneControl]] since both classes [[LayoutDocumentPaneGroupControl]] and [[LayoutPanelControl]] are derived from the [LayoutGridControl&lt;T&gt;](LayoutGridControls) class.

**Summary**: Layout model to control association is created via parameterized constructors in a given control class. The visual tree is then created when a control is initialized and visual children (with their layout models) are assigned to the Children properties (if the control was derived from `Grid` or `TabItem`).