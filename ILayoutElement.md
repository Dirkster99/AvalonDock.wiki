- [ILayoutElement (Interface Definition)](https://github.com/Dirkster99/AvalonDock/blob/master/source/Components/Xceed.Wpf.AvalonDock/Layout/ILayoutElement.cs) : [[ILayoutElement]]
- [ILayoutElement (Interface Design)](ILayoutItem-(Interfaces))

The `public interface ILayoutElement` can be used to:
- Manipulate the children of a given Parent layout object or
- manipulate the children of the layout root.

## Interfaces
- [System.ComponentModel.INotifyPropertyChanged](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged)
- [System.ComponentModel.INotifyPropertyChanging](https://docs.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanging)

## Properties

- [[ILayoutContainer]] Parent { get; }
- [[ILayoutRoot]] Root  { get; }
