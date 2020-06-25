# Version 4.0 - Back to the Roots

The release of **AvalonDock Version 4.0** introduces 2 breaking changes:
- a change in the [namespaces used](#Namespace-Change) and
- a change on the [serialization/deserialization of floating document windows](#Serializing-Floating-Document-Windows).

## Namespace Change

The release of **AvalonDock Version 4.0** introduces a **small breaking change**, which is that we are going back
to using the namespace names and library names as they were used in AvalonDock Version 2.0 and earlier releases.

This breaking change is small because its easy to adjust in a client application. Nevertheless, its relevant for anyone:

- changing from the Xceed project to this project
- upgrading to version 4.0 or later from version 2.1 - version 3.6.2 (of [this project](https://github.com/Dirkster99/AvalonDock))

To upgrade on either of the above paths, you should:
- un-install your current NuGet version,
- re-install the same NuGet references using version 4.0 or later,
- Search and replace the following strings:  
  - Search: "Xceed.Wpf.AvalonDock" - Replace: "AvalonDock"
  - Search: "http://schemas.xceed.com/wpf/xaml/avalondock" - Replace: "https://github.com/Dirkster99/AvalonDock"

You typically want to search and replace these strings in *.cs and *.xaml files. But there may be other files depending
on your project. Here are the sample references and search/replace dialogs that I've used to adjust [Edi](https://dirkster99.github.io/Edi/)
for this breaking change:

![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Version4/Edi_References.png)

I took a note of the above NuGet references, uninstalled them, installed the same references for version 4.0, and implemented the search and replace dialogs as shown below.

![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Version4/FindReplace.png)
![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Version4/FindReplace1.png)

Here is the actual [commit necessary to implement this upgrade in Edi](https://github.com/Dirkster99/Edi/commit/42a7178ee34de3fba217329a349bc37089120cfa).

## Reference

Here is a reference to the commit that introduced this breaking change:
- **Breaking Change** [Changed namespaces to AvalonDock (as authored originally in version 2.0 and earlier)](https://github.com/Dirkster99/AvalonDock/pull/102) See also [Issue #108](https://github.com/Dirkster99/AvalonDock/issues/108)

# Serializing Floating Document Windows

AvalonDock version 4.0 introduced a breaking change in which previously serialized layouts **containing a floating document window** cannot be deserialized in version 4.0. See this issue entry [for more details](https://github.com/Dirkster99/AvalonDock/issues/167#issuecomment-646737299) and a an [upgrade solution](https://github.com/Dirkster99/AvalonDock/issues/167#issuecomment-649309711).
