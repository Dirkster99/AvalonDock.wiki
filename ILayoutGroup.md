- [ILayoutGroup (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/ILayoutGroup.cs) : [[ILayoutContainer]]
- [ILayoutGroup (Interface Design)](ILayoutItem-(Interfaces))

The **public** ILayoutGroup interface can be used to:
- manipulate/browse the children of the layout object that implements this interface (via [[ILayoutContainer]]) as well as
- manipulate/browse the children of the Parent or Root object of the object that implements this interface (via [[ILayoutElement]]).

This interface also adds an event to inform listeners when the collection of Children of [[ILayoutElement]]s has changed
and provides additional methods to determine whether

- a given [[ILayoutElement]] is part of the children collection (and what its index was),
- and allows index based manipulation (insert, remove, replace) of the ``[[ILayoutElement]] Children`` collection.

The ILayoutGroup interface is implemented directly or in-directly by:
- [LayoutGroup](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/LayoutGroup.cs)
- [[LayoutDocumentPaneGroup]]
- [[LayoutPanel]]
- [[LayoutAnchorablePaneGroup]]

# Events

```C#
event EventHandler ChildrenCollectionChanged;
```

# Methods

```C#
int IndexOfChild( ILayoutElement element );
```

```C#
void InsertChildAt( int index, ILayoutElement element );
```

```C#
void RemoveChildAt( int index );
```

```C#
void ReplaceChildAt( int index, ILayoutElement element );
```
