All screenshots below are from the <a href="https://github.com/Dirkster99/AvalonDock/tree/master/source/MLibTest">MLibTest</a> WPF client based on:
- <a href="https://github.com/Dirkster99/MLib">MLib</a> and
- <a href="https://github.com/Dirkster99/AvalonDock/tree/master/source/Components/Xceed.Wpf.AvalonDock.Themes.VS2013">VS 2013 Dark</a> (Accent Color Gold)/Light (Accent Color Blue) theme

on Windows 10.

The demo program shows how you can change your accent color on Windows 10 and how AvalonDock will follow that color. There is no Accent Color setting on Windows 7, which is why the demo application only supports a blue accent color on Windows 7. Any application can of course use a <a href="https://github.com/Dirkster99/ColorPickerLib">color picker</a> to enable an *application specific* definition of an accent color (on any operating system), but this is currently not in the scope of the demo application.

Similar results are possible with other theming libraries (e.g.: <a href="https://github.com/MahApps/MahApps.Metro">MahApps.Metro</a> or <a href="https://github.com/firstfloorsoftware/mui">MUI</a>) since the implementation follow these <a href="https://www.codeproject.com/Articles/1236588/File-System-Controls-in-WPF-Version-III">guidelines</a>.

The Docking Buttons are defined in XAML, which ensures a good looking image on all resolutions, even 4K or 8K, and enables us to color theme consistently with the Window 10 <b>Accent Color</b>.

<table width="100%">
   <tr>
      <td>Description</td>
      <td>Dark</td>
      <td>Light</td>
   </tr>
   <tr>
      <td>Dock Document</td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Dark/DockDocument.png" width="400"></td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/DockDocument.png" width="400"></td>
   </tr>
   <tr>
      <td>Dock Document</td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Dark/DockDocument_1.png" width="400"></td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/DockDocument_1.png" width="400"></td>

   </tr>
   <tr>
      <td>Dock Tool Window</td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Dark/DockToolWindow.png" width="400"></td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/DockToolWindow.png" width="400"></td>
   </tr>
   <tr>
      <td>Document</td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Dark/Document.png" width="400"></td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/Document.png" width="400"></td>
   </tr>
   <tr>
      <td>Tool Window</td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Dark/ToolWindow.png" width="400"></td>
      <td><img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Light/ToolWindow.png" width="400"></td>
   </tr>
</table>

# Change Accent Color
<img src="https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/VS2013/AD_MLib/Dark/ChangeAccentColor.png" width="800">

Click the ***OK*** button to change the ***Accent Color*** of the demo application at run-time.