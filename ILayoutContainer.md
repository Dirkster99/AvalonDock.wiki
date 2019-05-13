- [ILayoutContainer (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/ILayoutContainer.cs) : [[ILayoutElement]]
- [ILayoutContainer (Interface Design)](ILayoutItem-(Interfaces))

The `public interface ILayoutContainer` is derived from the [[ILayoutElement]] interface and can be used to:

- Browse towards the Parent or Root element (via [[ILayoutElement]]) of a layoutable object or
- manipulate children elements by removing or replacing them with another object that implements [[ILayoutElement]].

## Properties
- [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable)<[[ILayoutElement]]> Children { get; }
- int ChildrenCount { get; }

## Methods

- void RemoveChild( [[ILayoutElement]] element );
- void ReplaceChild( [[ILayoutElement]] oldElement, [[ILayoutElement]] newElement );
