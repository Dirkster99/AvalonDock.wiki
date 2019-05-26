Users of this library have reported that tey would like to use the libraries at **dirkster99/AvalonDock** together with the original [Extended WPF Toolkit](https://github.com/xceedsoftware/wpftoolkit) but were not able to do it because of collisions in the names of the binaries and versions. This page lists a sequence of steps that you can use to resolve this issue and use both, the libraries in this repository together with the original toolkit.

So, you:
1. download the files and unzip the sources,
2. Delete the sub-folders with the AvalonDock sources
3. Open the solution in VS - you should see this:
![screenshot0](https://user-images.githubusercontent.com/2129700/58043179-cf702c00-7b3c-11e9-8519-f0c2bcd2f118.png)

4. Now, select the AvalonDock projects and delete them as well:
![screenshot1](https://user-images.githubusercontent.com/2129700/58043222-e7e04680-7b3c-11e9-9391-8c9446bcd95c.png)

5. Now, right click th solution and select **Manage Nuget packages for solution...** to add each of the AvalonDock packages you just removed:
![screenshot2](https://user-images.githubusercontent.com/2129700/58043331-2b3ab500-7b3d-11e9-845e-8de5d0e5c8bb.png)
![screenshot3](https://user-images.githubusercontent.com/2129700/58043338-2fff6900-7b3d-11e9-8d41-04337e378023.png)
![screenshot4](https://user-images.githubusercontent.com/2129700/58043349-37bf0d80-7b3d-11e9-9bcf-43463729a909.png)
![screenshot5](https://user-images.githubusercontent.com/2129700/58043357-3ee61b80-7b3d-11e9-9004-4330927d5218.png)

You should now be able to compile and checkout the application within the LiveExplorer (which you do not need for the NuGet publishing but its up to you if you leave it or not).

Now, once you have compiled and tested it, be sure to Select **Release** and Build it one more time.
Exit VS and browse into the sub-folder path:
wpftoolkit-master\ExtendedWPFToolkitSolution\Src\Xceed.Wpf.Toolkit\bin\Release

Here, you should see all the binaries that you want in your nuget - how you [create and publish your nuget package](https://docs.microsoft.com/en-us/nuget/create-packages/overview-and-workflow) is up to you - there are many ways to do it

- but if you are realy clever you will use an automated [CI based](https://github.com/marketplace/category/continuous-integration) tool which works with GitHub
- because this will let you click re-build everytime you want an updated toolkit whenever I might have updated AvalonDock with another fix
- that means you can publish another updated toolkit nuget without using your local computer 

- I can help you setting this up with [AppVeyor](https://www.appveyor.com/docs/nuget/) provided you have created a GitHub Project with the above sources

