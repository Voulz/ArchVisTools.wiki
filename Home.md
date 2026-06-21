# ArchVisTools Overview
Welcome to the ArchVisTools wiki!  

![CineCameraCombined](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/MarketingImages/CineCameraCombined.png)

This wiki details the use of every element available in the `ArchVisTools` plugin.  
This plugin requires the `Movie Render Queue` and `Dataprep Editor` plugins to be enabled as it provides tools for both. 

Please check the page you would like to see on the sidebar for more details about the provided tools.

If you have any `Issue` or `Feature Request`, please do so in the [Issues](https://github.com/Voulz/ArchVisTools/issues)

**Please wait a few days after an update of the engine to ensure I have time to test the plugin and to make any necessary adjustments.**

# Quick start guide

1. Once the plugin is installed, you can add an ArchVisCineCamera to your scene, either by clicking on your `Viewport Options` dropdown, then `Create Camera Here` > `ArchVisCineCameraActor`, or by searching `ArchVisCineCameraActor` in the `Place Actors` panel.  
![Via Create Camera Here](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Actor_CreateCameraHere_.jpg)  
![Via Place Actors](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Actor_PlaceActors_.jpg)

1. Once the `ArchVisCineCameraActor` is selected, you can access the perspective correction options in the details panel. Ensure `Correct Perspective` is checked and you can adjust the amount of correction via `Correction Strength`.  
![Perspective Correction Options](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Actor_CorrectPerspective6.jpg)

1. We need to create a `Level Sequence` to export it in `Movie Render Queue`. Right click in the `Content Browser` and under `Animation`, create a new `Level Sequence`. In the `Sequencer` window, drag the `ArchVisCineCamera` from the `Outliner`.  
![New Level Sequence](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UnrealEditor_NewLevelSequence.jpg)
![Drag from Outliner to Sequencer](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/UnrealEditor_Sequencer.jpg)

1. To export the view via `Movie Render Queue`, add the newly created `Level Sequence` and, in the render settings, make sure to add any of the `[Arch Vis]` render passes and to remove the default `Deferred Rendering` Pass.  
![ArchVis Deferred Rendering passes](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_MRQ_Deferred%20Rendering1_.jpg)  
![ArchVis Deferred Rendering passes](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_MRQ_Deferred%20Rendering2_.jpg)  

# Changelog

## v1.6.7 (2026 06-21):

- Support for UE 5.8

## v1.6.6.1 and v1.6.5.2 (2026 05-30):

- Updated plugin for UE 5.6 and UE 5.7 to support deprojection from the ArchVis Camera
- version from UE 5.7 should be compatible with UE 5.8 Preview, but requires manual compiling

## v1.6.6 (2025 11-15):

- Support for UE 5.7

## v1.6.5 (2025 06-17):

- Support for UE 5.6

## v1.6.4 (2025 02-03):

- Fixes for UE 5.5:

  - High Resolution Rendering is not compatible with ArchVis Cine Camera and a regular Deferred Pass, keep using the ArchVis Deferred Passes instead

  - Fix for control of the ArchVis Camera from Blueprint

## v1.6.3 (2024 11-19):

- Support for UE 5.5

## v1.6.2 (2024 09-10):

- [Fix] Allow Multi Camera export on UE 5.4

## v1.6.1 (2024 07-24):

- [Fix] Fixed an issue with Simulate and with GameMode on UE 5.4

## v1.6.0 (2024 04-27):

- Compatible with UE 5.4

## v1.5.5 (2024 03-26):

- Compatible with UE 5.4 Preview

## v1.5.4 (2023 09-23):

- [Fix] Fixed a packaging issue on UE 5.3

## v1.5.3 (2023 09-10):

- Compatible with UE 5.3

## v1.5.1 (2023 04-03):

- Compatible with UE 5.2 Preview 1.

## v1.5 (2022 11-20):

- Compatible with UE 5.1.
- **Path Tracer not rendering with lower end graphic cards due to changes in the Engine.** I am actually not able to test the Path Tracer pass anymore :(
- Better support of NearClipPlane in the editor. Default CineCameras now have the property `Custom Near Clip Plane` that you should use instead but it currently cannot be animated. You can still use the property `Override Near Clip Plane` of the ArchVis Camera which is animatable.
- [Fix] Fixed a bug where the render from the Movie Render Queue wasn't matching the viewport when the Filmback settings of the camera were different from the aspect ratio of the output.

## v1.4.2 (2022 10-23):

- Compatible with UE 5.1 Preview 2 (not Preview 1).
Still issues with the default Movie Render Queue Passes ObjectID not exporting on exr (has been reported to Epic) and Path Tracer not rendering with lower end graphic cards.

## v1.4.1 (2022 08-09):

- Bug Fix on the Movie Render Queue Settings needing a manual reset when reloading a preset.
- Small fixes on a few Dataprep recipies.

## v1.4 (2022 04-19):

- Now compatible with Unreal Engine 5.0 (5.0.0 - 5.0.3)

## v1.3 (2022 03-01):

- Now compatible with Unreal Engine 5 Preview 1

## v1.2 (2022 02-15):

- Added support for High Res Rendering
- The ArchVisCineCamera should now also be accessible through Place Actors > Cinematic

## v1.1 (2021 12-12)

- added the **Movie Render Queue Pass [ArchVis] Object Id (Limited)**
- Custom Dataprep Blueprints have been converted to C++ to make it easier to update in the future and to handle multiple engine versions.  The Blueprint versions have been deprecated and will be deleted in the future. Newly created nodes will automatically use the C++ version.

## v1.0 (2021 11-02)

- Initial Release