> _ArchVis Tools v1.3 is currently only available with UE4.27 and is compatible with UE5 Early Access 2 and UE5 Preview 2._  
> **Official support for UE5 will only be added once UE5 official release is out.**

# UE5
As it is taking a lot more time than expected to have the plugin correctly processed by Epic (a lot of plugins getting updated right now), here are the instructions to make the plugin compile for UE5. Please keep it separate from the UE4 version as this change will stop the plugin from comiling for UE4.

You can open this file (with Notepad for example) in the plugins folder:  
`ArchVisTools/Source/ArchVisToolsEditor/Private/Dataprep/DataprepArchVisEditingOperation.cpp`

and replace line 161 :  
`BBox += Transform.TransformPosition(VertexBuffer->VertexPosition(Index));`  
with:  
`BBox += Transform.TransformPosition(FVector(VertexBuffer->VertexPosition(Index)));`

I think that should be enough for it to compile with UE5, and the camera and movie render queue should also work; please follow the instructions below regarding compiling for UE5 Early Access 2 to do so.
This might make the plugin not work in UE4, so only do that only in your UE5 project.

Hope that helps while I am sorting the upload to the marketplace.


# UE5 Preview 1/2
You can follow the instructions below, but make sure to save the plugin in the UE_5.0 engine folder in the end instead of the UE_5.0EA.

# UE5 Early Access 2
The instructions below are to install ArchVis Tools v1.3 for UE5 Early Access 2.  
You can follow along with this video:  
https://youtu.be/7WYlz61TCoU  

## Part 1 - Compile the plugin in UE5

1. From the Epic Games Launcher, install the ArchVisTools plugin to `Unreal Engine 4.27`.

1. Once done, the source files of the plugin should be accessible at: `C:\Program Files\Epic Games\UE_4.27\Engine\Plugins\Marketplace\ArchVisTools`  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_2_UE4_EngineFolder.jpg)  
_If you copy this folder directly in the UE5 Plugins folder, it will not work so you will need to compile it with UE5._  

1. Open `UE5 Early Access 2` and create a new `C++ project`.  
_For reference, I created a new project with the `C++ First Person Template` that I called `TempUE5` which is located on my PC at `C:\Unreal Projects\TempUE5`_

1. Once it is compiled and ready, close the project and open the newly created `Project Folder` (in my case located at `C:\Unreal Projects\TempUE5`) and create a new folder called `Plugins`:  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_4_TempUE5_ProjectFolder_Plugins.jpg)  
and copy in there the ArchVisTools plugin folder from
`C:\Program Files\Epic Games\UE_4.27\Engine\Plugins\Marketplace\ArchVisTools` :
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_4_TempUE5_ProjectFolder_Plugins_ArchVisTools.jpg)  

1. You can now open the project with UE5.  
**You will always get a popup saying that the plugin is designed for UE 4.27 which is fine, just load it anyway.**  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_6_ArchVisToolsIncompatible.jpg)  
It will then ask you to rebuild the modules and click Yes.  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_6_MissingModules.png)  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_6_Rebuilding.png)  

1. Once done, the project will open and you will be able to use the plugin:  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_7_CreateCamera.png)  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_7_Viewport.png)  

## Part 2 - Make the plugin available for all UE5 projects

1. Well done, but the plugin is now only available in this project, so we need to copy it back to the Engine.  
Close the project and go back to the project Plugins folder and cut the ArchVisTools folder:
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/2_1_Cut.jpg)  

1. Then navigate to the UE5 Engine folder `C:\Program Files\Epic Games\UE_5.0EA\Engine\Plugins\` and create a new folder called `Marketplace` (to follow what was done in the UE4.27 Plugins folder):  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/2_2_Plugins_Marketplace.jpg)  
and paste the ArchVisTools plugin from the project Plugins folder:  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/2_2_Plugins_Marketplace_ArchVisTools.jpg)  
Your project Plugins folder should now be empty:  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/2_2_TempUE5_Plugins.jpg)  

1. You can now restart the project and everything should work as expected!

## Part 3 - Ensure the plugin is available on other projects

If you have another UE5 project and the `ArchVisCineCameraActor` is not available, ensure that the plugin is enabled (`Edit` > `Plugins` > Search `ArchVis Tools` and turn it on) as it is not by default.  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/3_Edit_Plugins.jpg)  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/3_ArchVisToolsEnabled.jpg)  


**If you have any issue, send me a message with the steps you have taken, what worked and what didn't.**