# Tool Window Layout (Load/Save)

1. Delete the AvalonDock layout file that is loaded on start-up  
  MLibTest\bin\Debug\AvalonDock.Layout.config

2. Start MLibTest\bin\Debug\MLibTest.exe  
  Drag the Color Picker (tool window) to the right side and make the Spectrum Slider
  align with the combo box above it
 
3. Click File>New to create a new file  
  **Expectation**: Test application should look like below  
  (Tool Window (x) close button is visible as long as caption and other buttons fit into small size)
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/General/00_InitialLayout.png)

4. Resize the MainWindow into its minimal size (try minimal height and/or width)  
  **Expectation**: The [[DockingManager]] control (and some elements in it) cannot have a negative size. So, resizing stops either at a sensible default value or at the height/width of **0**.  
    
  Resize the MainWindow to a smaller size  
  **Expectation**: Tool Window gets smaller when document is at minimal size as shown below  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/General/01_SmallLayout.png)

5. Click Maximize (button) in right top of MainWindow  
  **Expectation**: Color Picker (toolwindow) is shown with previsouly set size  
  (Spectrum Slider align with the combo box)  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/General/02_MaximizedLayout.png)

6. Click Restore (button) in right top of MainWindow  
  **Expectation**: Small ToolWindow is shown again as before maximization

7. Drag Tool 3 (toolwindow) to the left side of the document and repeat previous test steps 4-6
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/General/03_Layout_With_2_Tools.png)  
  **Expectation**: Application should look like in below screenshots
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/General/04_SmallLayout.png)  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/General/04_MaximizedLayout.png)

8. Click Restore (button) in right top of MainWindow  
   Click Close Application X (button) in right top of MainWindow  
   Restart MLibTest
  **Expectation**: Layout should be reloaded and application should look as previously layouted  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/General/03_Layout_With_2_Tools.png)  
    
  **Issue**: Layout is saved with small tool window  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/General/05_LayoutAfterReloadFromSmallWindow.png)

# AutoHide

1. Delete the AvalonDock layout file that is loaded on start-up  
  MLibTest\bin\Debug\AvalonDock.Layout.config

2. Start MLibTest\bin\Debug\MLibTest.exe  
  Drag the Color Picker (toolwindow) to the right side and make the Spectrum Slider
  align with the combo box above it
  
3. Click File>New to create a new file
  Resize the Window to a smaller size  
  **Expectation**: Test application should look like below  
  (toolwindow (x) close button is visible as long as caption and other buttons fit into small size)
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/AutoHide/00_InitialLayout.png)
  
4. AutoHide Color Picker (toolwindow)  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/AutoHide/01_AutoHideOnSmallWindow.png)

5. **Expectation**: The toolwindow auto hides on the side where it was docked
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/AutoHide/01_AutoHideOnSmallWindow_Result.png)

6. Click Maximize (button) in right top of MainWindow  
  **Expectation**: Color Picker (toolwindow) is still auto hidden  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/AutoHide/02_MaximizeWindow.png)

7. Click AutoHide (button) to restore the toolwindow in the layout
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/AutoHide/03_ClickAutoHide_ToUnhide.png)

8. **Expectation**: Color Picker (toolwindow) is restored in its previous position with its previous width  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/AutoHide/03_ClickAutoHide_ToUnhide_result.png)

9. Click Restore (button) in right top of MainWindow  
  Resize the Window to a smaller size  
  Click Close Application X (button) in right top of MainWindow  
  Restart MLibTest  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/AutoHide/04_Restore_CloseApp.png)

10. **Issue**: Toolwindow is restored with small size (not with size setup via GridSplitter)
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/AutoHide/05_RestartApp_Bug.png)

# Hide

1. Delete the AvalonDock layout file that is loaded on start-up  
  MLibTest\bin\Debug\AvalonDock.Layout.config

2. Start MLibTest\bin\Debug\MLibTest.exe  
  Drag the Color Picker (tool window) to the right side and make the Spectrum Slider
  align with the combo box above it
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/Hide/00_InitialLayout.png)
  
3. Resize the MainWindow to a smaller size  
  **Expectation**: Test application should look like below  
  (Tool Window (x) close button is visible as long as caption and other buttons fit into small size)
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/Hide/01_SmallLayout.png)

4. Click tool window (x) Hide button  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/Hide/03_HideToolWindow.png)

5. **Expectation**: Color Picker (toolwindow) is no longer visible  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/Hide/03_HideToolWindow_Result.png)

6. Select Tools>Color Picker to reload Color Picker (toolwindow)  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/Hide/04_ReopenColorPicker.png)
  
7. **Issue**: Color Picker (toolwindow) is visible in its default location  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/Hide/05_ColorPickerReopensInDefault.png)

# Complex Layouts

1. Delete the AvalonDock layout file that is loaded on start-up  
  MLibTest\bin\Debug\AvalonDock.Layout.config

2. Start MLibTest\bin\Debug\MLibTest.exe  
  Construct more complex toolwindow layouts (including docking in other positions)  
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/ComplexLayouts/SampleLayouts.png)
  
3. Resize the MainWindow to a smaller size  
  **Expectation**: Test application should look like below  
  (Tool Window (x) close button is visible as long as caption and other buttons fit into small size)
  ![](https://raw.githubusercontent.com/Dirkster99/Docu/master/AvalonDock/Wiki/TWSize/ComplexLayouts/SmallSampleLayout.png)

4. Repeat all test steps in previous sections with the variations of complex toolwindow layouts...
