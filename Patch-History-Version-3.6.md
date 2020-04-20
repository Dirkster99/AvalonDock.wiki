See [[Patch-History]] page for list of other versions.

## Patch History for AvalonDock 3.6.2
- [Fixed issue #92 Always update floating properties](https://github.com/Dirkster99/AvalonDock/issues/92) Thanx to [scdmitryvodich](https://github.com/scdmitryvodich)

- [Fixed issue #95 AvalonDock: Autohidden Anchorable appears totally invisible after dragging](https://github.com/Dirkster99/AvalonDock/issues/95)

- [System.ArgumentOutOfRangeException in LayoutAnchorableTabItem.OnMouseEnter line](https://github.com/Dirkster99/AvalonDock/issues/90) Thanx to [sharpSteff](https://github.com/sharpSteff)

## Patch History for AvalonDock 3.6.1

- [Fixed issue #81 with docked pane becomes not visible (overlapped)](https://github.com/Dirkster99/AvalonDock/pull/82) Thanx to [scdmitryvodich](https://github.com/scdmitryvodich)

- [Fixed issue #83 with LayoutDocument disappearance](https://github.com/Dirkster99/AvalonDock/pull/84) Thanx to [scdmitryvodich](https://github.com/scdmitryvodich)

- [Fixed InvalidOperationException when deserializing layout](https://github.com/Dirkster99/AvalonDock/issues/59) [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/86)

- [Fixed LayoutRoot implementation of IXmlSerializable.ReadXml to read the end element](https://github.com/Dirkster99/AvalonDock/issues/88) thanx to [prmartinuk](https://github.com/prmartinuk)

## Patch History for AvalonDock Version 3.6

- selecting a new LayoutAnchorableTabPanel from an auto sized width panel, will no longer undock the LayoutAnchorableTabPanel [@dirkster99](https://github.com/Dirkster99/AvalonDock/commit/8dfde7b011b30f4f9576cf414eb87090e4544aeb)

- null checks will now prevent crashes when creating the View [@dirkster99](https://github.com/Dirkster99/AvalonDock/commit/fdc7f6af4941690a3bc7852d09394e7d87bd4c23) [@dirkster99_1](https://github.com/Dirkster99/AvalonDock/commit/c06efac6479a3bad1417356e39f5974dadedc662)

- LayoutAnchorablePanes now have the possibility to be docked in a LayoutAnchorableFloatingWindow, when hosted in a WinForm [@dirkster99](https://github.com/Dirkster99/AvalonDock/commit/aed7a02470d52e4a29264c710f8edd7b5e63fa21)

- LayoutContent.ContentID is now a bindable dependency property (@dirkster99)[https://github.com/Dirkster99/AvalonDock/commit/9fa76a74fae69865d1adfee0dc8865d8085e03e5]

- floating windows will no longer have blurry buttons (@dirkster99)[https://github.com/Dirkster99/AvalonDock/commit/813f4bae9aa6525fabbe3b045ab968af5d69a276]

- modifying the theme will now update the side anchored items [@dirkster99](https://github.com/Dirkster99/AvalonDock/commit/f0afbfe18abfbf32aa3bac088c68dbc8f898c95d) [@dirkster99_1](https://github.com/Dirkster99/AvalonDock/commit/bd740e30ebd277f82716e6dc50442471d8e0d64b)

- to improve the performance when the LayoutGridControl is initialized, children are now updated only for DirectChildren changes [@dirkster99](https://github.com/Dirkster99/AvalonDock/commit/f7427b756211c3a0a533a13ae24f59fbdf3b817b)

- when the last LayoutDocument is removed, the DockingManager.ActiveContent will no longer have a reference to this last removed LayoutDocument, to prevent a memory leak [@dirkster99](https://github.com/Dirkster99/AvalonDock/commit/37109e1d8431d30651fcffcfd0b5aacf6484573a) [@dirkster99_1](https://github.com/Dirkster99/AvalonDock/commit/b054943a51c8baabd9a4a7caff401fc4c00839ba)  
  
- the DockingManager.AnchorTemplate property will now be applied to LayoutAnchorable controls.  
  [@dirkster99](https://github.com/Dirkster99/AvalonDock/commit/f0afbfe18abfbf32aa3bac088c68dbc8f898c95d)

- using frame navigation with LayoutAnchorableFloatingWindow will no longer cause a crash.  
  [@dirkster99](https://github.com/Dirkster99/AvalonDock/commit/deab47852eed20369d1781db35a44bd4df6f6164)

- Removed unused code  
  [@dirkster99](https://github.com/Dirkster99/AvalonDock/commit/7f6646bc9227348f4699613d8a352ac93efccb33)
