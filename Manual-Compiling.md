# UE5
**ArchVis Tools v1.6.4 is compatible with UE5.5 and you will be able to download it straight from the Marketplace/Epic Game Launcher when the update is processed by Epic.**

# UE 5.6 Preview 
  
I am not able to make the plugin available from the launcher as UE 5.6 is not officially released.  
In the meantime, to install the plugin for UE 5.6 Preview, you will need to manually adjust the lines below:
```
// --- in Source\ArchVisTools\Public\ArchVisSceneCaptureComponent2D.h ---
// line 45 should now look like this
virtual void UpdateSceneCaptureContents(FSceneInterface* Scene, class ISceneRenderBuilder& SceneRenderBuilder) override;

// ---  in Source\ArchVisTools\Private\ArchVisSceneCaptureComponent2D.cpp --- 
// line 49 should now look like this
void UArchVisSceneCaptureComponent2D::UpdateSceneCaptureContents(FSceneInterface* Scene, ISceneRenderBuilder& SceneRenderBuilder)

// and line 60:
Super::UpdateSceneCaptureContents(Scene, SceneRenderBuilder);
```
Then, follow the instructions below and/or follow along with this video which were made for a previous version of the plugin:  
https://youtu.be/7WYlz61TCoU  

## Part 0 - Building a C++ Project in the Engine

The steps below require you to build a C++ Project. To ensure that the instructions below will work for you, please ensure that you can.  
Open the latest version of the Engine, create a new `C++ project` with the First Person Template.  
If the projects builds and run, you can follow the steps in Part 1.  
If not, you will need to follow these instructions: https://docs.unrealengine.com/5.1/en-US/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine/

## Part 1 - Compile the plugin in UE5.1

1. From the Epic Games Launcher, install the ArchVisTools plugin to `Unreal Engine 5.0`.

1. Once done, the source files of the plugin should be accessible at: `C:\Program Files\Epic Games\UE_5.0\Engine\Plugins\Marketplace\ArchVisTools`  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_2_UE5_EngineFolder.jpg)  
_If you copy this folder directly in the UE5 Plugins folder, it will not work so you will need to compile it with UE5.1._  

1. Open `UE5.1 Preview 2` and create a new `C++ project`.  
_For reference, I created a new project with the `C++ First Person Template` that I called `TempUE5` which is located on my PC at `C:\Unreal Projects\TempUE5`_

1. Once it is compiled and ready, close the project and open the newly created `Project Folder` (in my case located at `C:\Unreal Projects\TempUE5`) and create a new folder called `Plugins`:  
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/1_4_TempUE5_ProjectFolder_Plugins.jpg)  
and copy in there the ArchVisTools plugin folder from
`C:\Program Files\Epic Games\UE_5.0\Engine\Plugins\Marketplace\ArchVisTools` :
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

**This part is mot recommended. It would be preferred to just copy the newly compiled plugin folder to other projects and wait for the official version when 5.1 is out**  
1. Well done, but the plugin is now only available in this project, so we need to copy it back to the Engine.  
Close the project and go back to the project Plugins folder and cut the ArchVisTools folder:
![](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UE5%20Hotfix/2_1_Cut.jpg)  

1. Then navigate to the UE5 Engine folder `C:\Program Files\Epic Games\UE_5.1\Engine\Plugins\` and create a new folder called `Marketplace` (to follow what was done in the UE5.0 Plugins folder):  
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