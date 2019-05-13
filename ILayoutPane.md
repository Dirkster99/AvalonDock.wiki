- [ILayoutPane (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/ILayoutPane.cs) : [[ILayoutContainer]], [[ILayoutElementWithVisibility]]
- [ILayoutPane (Interface Design)](ILayoutItem-(Interfaces))

The public interface ILayoutPane is derived from:
- [[ILayoutContainer]]
- [[ILayoutElementWithVisibility]]

The **public** ILayoutPane interface can be used to:
- manipulate/browse the ``IEnumerable&lt;ILayoutElement&gt; Children`` collection of the layout object that implements this interface (via [[ILayoutContainer]]) as well as

- move a child from one index to another or
- remove a child at a given index position.

# Methods

## MoveChild
```C#
void MoveChild( int oldIndex, int newIndex );
```

## RemoveChildAt
```C#
void RemoveChildAt( int childIndex );
```
