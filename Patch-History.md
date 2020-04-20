The patch history shown here contains a history of previously released versions and their patches that are still available in the commit history of this project. The information listed here is no longer relevant for this project but is kept on record just in case someone needs it.

- [Patch History Version 3.6](Patch-History-Version-3.6)
- [Patch History Version 3.5](Patch-History-Version-3.5)

## Patch History for AvalonDock Version 3.5

## Fixes in Version 3.5.13

1) [#75 74 The old NullReferenceException comes back](https://github.com/Dirkster99/AvalonDock/pull/75) (thanx to [ppalazkov](https://github.com/ppalazkov) and [scorixear](https://github.com/scorixear))

2) [#72 Better experience draging documents arround](https://github.com/Dirkster99/AvalonDock/pull/72) (thanx to [jogibear9988](https://github.com/jogibear9988))

3) [#80 AvalonDock: LayoutItemTemplate not applied to Anchorable](https://github.com/Dirkster99/AvalonDock/issues/80)

## Fixes in Version 3.5.12

1) [#61 Repeatedly pressing Ctrl-Tab gets stuck at the bottom of the list of LayoutItems](https://github.com/Dirkster99/AvalonDock/pull/61) (thanx to [Darren Gosbell](https://github.com/dgosbell))

2) [#65 Support NetCore 3 based on Preview 8](https://github.com/Dirkster99/AvalonDock/pull/65) (thanx to [Jochen Kühner](https://github.com/jogibear9988))

## Fixes in Version 3.5.11

1) [#58 The minimum sizes of LayoutAnchorablePane children is based on DockMinSizes (DockMinWidth, DockMinHeight)](https://github.com/Dirkster99/AvalonDock/pull/58) (thanx to [scdmitryvodich](https://github.com/scdmitryvodich))  

2) [#60 Fix visibility bindings of undocked panels in specific cases](https://github.com/Dirkster99/AvalonDock/pull/60) (thanx to [scdmitryvodich](https://github.com/scdmitryvodich))

## Fixes in Version 3.5.10 

1) Made calculating of DockMinSize for panel based on children DockMinSize (thanx to [scdmitryvodich](https://github.com/scdmitryvodich))  
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/54)

2) Fixing [Issue 53  Can hide LayoutAnchorable using Alt+F4 when CanHide is false](https://github.com/Dirkster99/AvalonDock/issues/53)  
    - Including:  
      - Fix 2 in #53 NullReferenceException
      - Fix 3 in #53 System.ArgumentOutOfRangeException

3) Fixing [Issue #38 and #47](https://github.com/Dirkster99/AvalonDock/issues/47)

## Fixes in Version 3.5.9

1) Small breaking change in [Dirkster.AvalonDock.Themes.VS2013](https://github.com/Dirkster99/AvalonDock/wiki/WPF-VS-2013-Dark-Light-Demo-Client), Renamed DockingButtonForegroundArrowBrusKey to DockingButtonForegroundArrowBrushKey (thanx to [VNNCC](https://github.com/VNNCC))  
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/52)

2) Fix on FloatingWindow visibility when loading/unloading DockingManager control (thanx to [scdmitryvodich](https://github.com/scdmitryvodich))  
   - [@dirkster #51](https://github.com/Dirkster99/AvalonDock/pull/51) related to [#36](https://github.com/Dirkster99/AvalonDock/pull/36)

## Fixes in Version 3.5.8

1) Added [ca-es localization](https://github.com/Dirkster99/AvalonDock/wiki/Localization). Updated [es localization](https://github.com/Dirkster99/AvalonDock/wiki/Localization). (thanx to [xnaval](https://github.com/xnaval))  
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/40)

2) Fix Visibility issue on closing LayoutFloatingWindowControl (thanx to [scdmitryvodich](https://github.com/scdmitryvodich))  
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/44)

3) Adding support for Japanes, Korean, and Polish  
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/45)

4) [#42](https://github.com/Dirkster99/AvalonDock/issues/42) Fix Dispatcher Suspend Exception issue (thanx to [vkotenev-sc](https://github.com/vkotenev-sc), [scdmitryvodich](https://github.com/scdmitryvodich))  
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/43)  
  
    [#46](https://github.com/Dirkster99/AvalonDock/pull/46) Check if we are not on the UI thread before doing Dispatcher.Invoke (thanx to  [dgosbell](https://github.com/dgosbell), [vkotenev-sc](https://github.com/vkotenev-sc))
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/46) (related to [#42](https://github.com/Dirkster99/AvalonDock/issues/42)) 

## Fixes in Version 3.5.7

1) Fix Visibility issues in LayoutFloatingWindowControl (thanx to [scdmitryvodich](https://github.com/scdmitryvodich)) 
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/36) see also [#51](https://github.com/Dirkster99/AvalonDock/pull/51) in later version

2) Fixed sizing behavior of anchorable panels (thanx to [scdmitryvodich](https://github.com/scdmitryvodich)) 
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/37) [Issue 37](https://github.com/Dirkster99/AvalonDock/issues/37)  
  [@dirkster](https://github.com/Dirkster99/AvalonDock/commit/ee4c8c9a5d25a54562089469754094f21af6cd34)
  
## Fixes in Version 3.5.6

1) Check in LayoutAnchorable Hide method to avoid null reference exception (thanx to [gpetrou](https://github.com/gpetrou)) 
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/32)

2) Check if current application is not null in FocusElementManager (thanx to [gpetrou](https://github.com/gpetrou)) 
   - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/33)

3) Issue solved: Use [localized](https://github.com/Dirkster99/AvalonDock/wiki/Localization) resource instead of constant string in [VS 2013 Theme](https://github.com/Dirkster99/AvalonDock/wiki/WPF-VS-2013-Dark-Light-Demo-Client) (thanx to [RohanTPillai](https://github.com/RohanTPillai))

### Fixes in Version 3.5.5

1) Improved 2nd Monitor display with maximized Layoutanchorable (toolwindow) and mutliple docked toolwindows inside (thanks to [mbullock976](https://github.com/mbullock976) for testing [Issues #27](https://github.com/Dirkster99/AvalonDock/issues/27))

2) Bug fix on crash with FloatingLayoutanchorable (floating toolwindow) for [Issues #28](https://github.com/Dirkster99/AvalonDock/issues/28)
  - [@dirkster](https://github.com/Dirkster99/AvalonDock/pull/31)

### Fixes in Version 3.5.4

1) BugFix Hidden anchorable cannot be shown again (Issue [#19](https://github.com/Dirkster99/AvalonDock/issues/19))
   - Plus start of Test Automation Client (thanx to [cswangrf](https://github.com/cswangrf))
   - <a href="https://github.com/Dirkster99/AvalonDock/commit/c1e5893827493c7b82cd0ae7f4d1395a0a5056f1">@Dirkster99</a>

2) <a href="https://github.com/Dirkster99/AvalonDock/wiki/CanDockAsTabbedDocument">CanDockAsTabbedDocument</a> (Added drag & drop support of LayoutAnchorable)
   (Issue [#18](https://github.com/Dirkster99/AvalonDock/issues/18))
   - <a href="https://github.com/Dirkster99/AvalonDock/commit/c1e5893827493c7b82cd0ae7f4d1395a0a5056f1">@Dirkster99</a>

3) Improved support for <a href="https://github.com/Dirkster99/AvalonDock/wiki/LayoutAnchorableFloatingWindow">LayoutAnchorableFloatingWindow</a> (floating tool window) on 2nd screen (Issue [#20](https://github.com/Dirkster99/AvalonDock/issues/20))
   - Added Reload of floating LayoutAnchable when maximized on 2nd screen
   - Added repositioning of floating LayoutAnchable when:
     - 2nd Monitor is not available or
     - changed resolution puts floating LayoutAnchable out of bounds
   - (thanx to [madenaras](https://github.com/madenaras))
   - <a href="https://github.com/Dirkster99/AvalonDock/commit/3522efc2c15d6521440e80936fcfcf4ad383fd19">@Dirkster99</a>

4) Added [zh-Hant](https://github.com/Dirkster99/AvalonDock/wiki/Localization) localization (thanx to [nuthrash](https://github.com/nuthrash)

### Fixed Crash on IsSelected Document Property
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1481">#1481</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/fabbd218beaa996a3176d39b698ce1990bdd9254">@Dirkster99</a>
Also Increased to Version 3.5.3.

### Fixed Issue about PanesTemplateSelector being ignored
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1440">#1440</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/fe18e81e9449962ce5e34e7b421f9f016eb4eb84">@Dirkster99</a>
Also Increased to Version 3.5.2.

### Increased to Version 3.5.1
- <a href="https://github.com/Dirkster99/AvalonDock/commit/8cb6565db294ed3fcb2ac502172f059d740f013d">@Dirkster99</a>

### Fixed Close Button Position in Generic Theme
- <a href="https://github.com/xceedsoftware/wpftoolkit/pull/1184/files">#1184</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/11709c6cbfc190e920fc62302b5922d666dbac29">@Dirkster99</a>

### DockingManager: ModelChange event happens before new LayoutDocumentItem is added
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1430">#1430</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/6d23da0ce95236ee77e53238cf60e679a3c8fb0e">@Dirkster99</a>

### Added resource file for AvalonDock for nl-BE
- [nl-BE](https://github.com/Dirkster99/AvalonDock/wiki/Localization)
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1424">#1424</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/70995417714f37d84659854245f0caad8e3c6d39">@Dirkster99</a>

### Fixed Crash while loading FLOATING DOCUMENT

Fixed Crash while loading (Deserialize) a layout with FLOATING DOCUMENT window.

NullReferenceException in LayoutDocumentFloatingWindowControl.OnInitialized:
Initialization in 2nd constructor was missing:
   _model = model;
   UpdateThemeResources();
   
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1442">Issue/Resolution is similar to #1442</a>, <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1448">#1448</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/f966d6ced92e658cd50e5505c38f869ebae00fba">@Dirkster99</a>

### Removed unused private field in LayoutAutoHideWindowControl
- <a href="https://github.com/Dirkster99/AvalonDock/commit/c4b60646fc0e2beb166f682a1f0e9b8e0532ec8d">@Dirkster99</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/1304e0c4fad40f2d057858712c3c5be86bf46509">@Dirkster99</a>

### Prevent crash from setting negative size
- <a href="https://github.com/RecursiveNerd/wpftoolkit/commit/38d36f236727cf48ab0e82e9794e1f927d059695">RecursiveNerd/wpftoolkit</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/19a07008cfeb352bba8bf371305e6be83541806d">@Dirkster99</a>

### Fix for issue #1379 as suggested by RecursiveNerd
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1379">#1379</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/f8be3fa041904b2cb9e55299a4497b288b145d00">@Dirkster99</a>

### Update zh-Hans translation #1383
- <a href="https://github.com/xceedsoftware/wpftoolkit/pull/1383/files">#1383</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/f8167d3ab094f65454e702347d50ac5cd1427da2">@Dirkster99</a>

### AvalonDock czech localization #1396
- <a href="https://github.com/xceedsoftware/wpftoolkit/pull/1396/files">#1396</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/c67e8583b596d7deacd0bda79f2448a47b5fc6d7">@Dirkster99</a>

### AvalonDock fixed misspelling when serializing DockMinWidth/DockMinHeight
- <a href="https://github.com/xceedsoftware/wpftoolkit/pull/1212">#1212</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/9230aad671817ef6e48e6b5dc59a98a583fe1bed">@Dirkster99</a>

### Clear Bindings #1360
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1360">#1360</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/33655c686faeded1f4bef8d22da8960a2a101b50">@Dirkster99</a>

### Theming ContextMenuEx in Metro
Re-styling this in AvalonDock since the menu on the drop-down button for more documents is otherwise black
- <a href="http://avalondock.codeplex.com/workitem/15743">http://avalondock.codeplex.com/workitem/15743</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/fd2186e31e34fa2c62dee7d0bd356f86c8f4729a">@Dirkster99</a>

### Drag and Drop on (scaled) 4K display
Drag and Drop of Document or ToolWindow content does not always work on (scaled) 4K display
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1357">#1357</a>
- <a href="https://github.com/Dirkster99/AvalonDock/issues/6">#6</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/86edf83d4232638eb0f5827f4b554dca7990f914">@Dirkster99</a>

### Crash Loading (Deserialized) Floating Tool Window Layout

Fixed Crash while loading (Deserialize) a layout from FLOATING tool window.
NullReferenceException in LayoutAnchorableFloatingWindowControl.OnInitialized

- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1442">#1442</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/f966d6ced92e658cd50e5505c38f869ebae00fba">@Dirkster99</a>

### LayoutRoot doesn't notify change for Children or ChildrenCount #1313
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1313">#1313</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/d65e9a9019867b1019810329727c154cc20b4c90">@Dirkster99</a>

### Fixed height of titles of floating windows #1203
- <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1203">#1203</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/5c22b1ea18a7b5b25b6a9cb328a1b4210474cbea">@Dirkster99</a>

### Initial AvalonDock Version 3.5
- <a href="https://github.com/xceedsoftware/wpftoolkit/tree/73b2e988dea6ea2e64bb11e8783b6bde66219ee1">Taken from this commit</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/89823735ab60ab90a84c6cae7c594e9ee7fe858c">@Dirkster99</a>

Please review the <a href="https://github.com/Dirkster99/AvalonDock/wiki/Patch-History">Patch History</a> page for more information on patches for previously released versions of AvalonDock.

## Patch History for AvalonDock Version 3.4

- <a href="https://github.com/xceedsoftware/wpftoolkit/commit/24ecc09cf35e7095ad02d0beecfd5bafd83d0658">Commit from xceedsoftware/wpftoolkit for Version 3.4</a>
- <a href="https://github.com/Dirkster99/AvalonDock/commit/b6b8248cad226bc264855cdbd7e27b9c34303d71">Local Commit in master for Version 3.4</a>

### Reapplied or New Fixes

<ul>
<li><a href="https://github.com/Dirkster99/AvalonDock/issues/11">DockingManager: ModelChange event happens before new LayoutDocumentItem is added</a>&nbsp;<a href="https://github.com/Dirkster99/AvalonDock/commit/e00b6ca88b0dbe8a7ab1803d0d700fde8ee51f8a">-&gt;</a></li>

<li><a href="https://github.com/xceedsoftware/wpftoolkit/issues/1424">Added resource file for AvalonDock for nl-BE</a>&nbsp;<a href="https://github.com/Dirkster99/AvalonDock/commit/6a796caa7270589cff9248e84cd8f60a03836f54">-&gt;</a></li>

<li><a href="https://github.com/Dirkster99/AvalonDock/issues/9">Fixed Auto Hide Layoutanchorabeles to left, right, top, or bottom of DockingManager layout</a>&nbsp;<a href="https://github.com/Dirkster99/AvalonDock/commit/ece04af23ed04a5ad4d8f2277e96bc7c41042b2c">-&gt;</a></li>
<li><a href="https://github.com/xceedsoftware/wpftoolkit/pull/1396">Corrected localization in zh-Hans in Version 3.4.0.6</a><br/>
<a href="https://github.com/xceedsoftware/wpftoolkit/pull/1383">Added Czech localization in Version 3.4.0.5</a><br/>
<a href="https://github.com/Dirkster99/AvalonDock/commit/ef4d5c9e11470025ff7d5577cac1e32ef67c39bf">-&gt;</a><br/>
</li>
<li><b><a href="https://github.com/xceedsoftware/wpftoolkit/issues/1379">Fix for issue #1379 AvalonDockCrash in LayoutGridControl after Resize - ArgumentException as suggested by RecursiveNerd</a>&nbsp;<a href="https://github.com/Dirkster99/AvalonDock/commit/79f3416ce520e74bba0371a0fb82c848fd3176c7">-&gt;</a></b></li>
</ul>

<b><a href="https://github.com/xceedsoftware/wpftoolkit/issues/1203">Fixed height of titles of floating windows #1203</a></b>

- Turn Height into MinHeight <a href="https://github.com/Dirkster99/AvalonDock/commit/1c2163e03178ed1a0cc3fafc57d0119b3a238d4a">-&gt;</a>
- Fix on UseLayoutRounding="True" <a href="https://github.com/Dirkster99/AvalonDock/commit/517ba40a63c7eaf080e1d95d65d28dd718fe4822">-&gt;</a>
<a href="https://github.com/Dirkster99/AvalonDock/commit/b567265c48b54a3abe6352d4f29b8ca6289c3e54">Commit</a>

<b><a href="https://github.com/xceedsoftware/wpftoolkit/pull/1311">System.InvalidOperationException when window docking #1311</a></b>
   <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1310">Check before Close in InternalClose #1310</a>
<a href="https://github.com/Dirkster99/AvalonDock/commit/ca7b02b76a430bb4b911d94f88c9136090f7690e">Commit</a>

<b><a href="https://github.com/xceedsoftware/wpftoolkit/issues/1313">LayoutRoot doesn't notify change for Children or ChildrenCount #1313</a></b>
<a href="https://github.com/Dirkster99/AvalonDock/commit/75b8b54a300c01dad731771e15cbce24d30b9012">Commit</a>

- descendants of LayoutElement notify when their Children and ChildrenCount properties change

- Fix for Issue <a href="https://github.com/Dirkster99/AvalonDock/issues/6">#6 Drag and Drop of Document or ToolWindow content does not always work on (scaled) 4K display</a>

- Fix for Issue <a href="https://github.com/xceedsoftware/wpftoolkit/issues/1360">#1360 Clear Bindings</a>

## Patch History for AvalonDock Version 3.3

- (FIXED in 3.4) AvalonDock Bug after reloading layout <a href="https://github.com/Dirkster99/AvalonDock/wiki/(Fixed)-AvalonDock-Bug-after-reloading-layout">-&gt;</a>

- (FIXED in 3.4) Save Tool Window to Bottom and Reload does not work <a href="https://github.com/Dirkster99/AvalonDock/wiki/AvalonDock-Bug2">-&gt;</a>

## Patch History for AvalonDock Version 3.2

- Fixing an old styling issue on the Document Context Menu which appears with
  white background when styling for dark <a href="https://github.com/Dirkster99/AvalonDock/commit/105e9d9519b2a711500245f0d6d6c517fce98109">-&gt;</a> 

- Applied fix to LayoutAnchorable drawn behind LayoutDocument since v3.1 <a href="https://github.com/Dirkster99/AvalonDock/commit/5a26edaef16063f01ca2d6a353a239ee84fa3c63">-&gt;</a>

- Fixed Close Button Position in Generic Theme <a href="https://github.com/Dirkster99/AvalonDock/commit/fa81b3f9f7e043a3dca3fa1007c23b8d4f229675">-&gt;</a>

- Turned Height in MinHeight <a href="https://github.com/Dirkster99/AvalonDock/commit/1c2163e03178ed1a0cc3fafc57d0119b3a238d4a">-&gt;</a>

- Added fix on UseLayoutRounding="True" <a href="https://github.com/Dirkster99/AvalonDock/commit/517ba40a63c7eaf080e1d95d65d28dd718fe4822">-&gt;</a>

- Correct Build Configs for Any CPU, x86, x64 <a href="https://github.com/Dirkster99/AvalonDock/commit/282fdf296745ad4ccbd1986d938ffea9efe0aa9c">-&gt;</a>

- Fixed DocManager.Layout Properties null after Layout load:
  LeftSide, TopSide, BottomSide, RightSide null bug after loading layout <a href="https://github.com/Dirkster99/AvalonDock/commit/06b9682c1d5cfb9e895f63fdbc2ae6e9532dfc53">-&gt;</a>

# Initial Commit
https://github.com/Dirkster99/AvalonDock/commit/4bcb07f45e89e416257e668a209b238a26e5f414

in this repository was taken from the last Edi build: 131594
<a href="http://edi.codeplex.com/releases/view/131594">from CodePlex</a>