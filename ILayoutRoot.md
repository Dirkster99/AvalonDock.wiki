The `public interface ILayoutRoot` can be used to query and manipulate the cild layout elements directly under to layout root.

## Properties

- [[DockingManager]] Manager { get; }

- [[LayoutPanel]] RootPanel { get; }

- [[LayoutAnchorSide]] TopSide { get; }
- [[LayoutAnchorSide]] LeftSide { get; }
- [[LayoutAnchorSide]] RightSide { get; }
- [[LayoutAnchorSide]] BottomSide { get; }

- [[LayoutContent]] ActiveContent { get; }

- ObservableCollection<[[LayoutFloatingWindow]]> FloatingWindows { get; }
- ObservableCollection<[[LayoutAnchorable]]> Hidden { get; }

## Methods
    void CollectGarbage();
