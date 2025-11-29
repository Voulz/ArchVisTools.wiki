The `ArchVis Cine Camera` allows the automatic correction of the perspective to become a full 2-Point Perspective, or anything in between.

With a regular `Cine Camera`, note how the vertical lines of the buildings converge:

![with a CineCamera](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Actor_CorrectPerspective1.jpg)

With an `ArchVis Cine Camera` and the `Correction Strength` turned on and set to a value of `1.0`, note how the vertical lines of the buildings stay vertical:

![with an ArchVis Cine Camera](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Actor_CorrectPerspective6.jpg)

![with an ArchVis Cine Camera](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Sequencer_CorrectPerspective.gif)

# ArchVisCineCameraActor

An `ArchVis Cine Camera Actor` is a Camera with a default `ArchVis Cine Camera Component`.

## Creating a new ArchVisCineCameraActor

Via `Place Actors`:

![ArchVis_Actor_PlaceActors](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Actor_PlaceActors_.jpg)

Via `Create Camera Here`:

![ArchVis_Actor_CreateCameraHere](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Actor_CreateCameraHere_.jpg)


# ArchVisCineCameraComponent

The `ArchVisCineCameraActor` relies on an `ArchVisCineCameraComponent` to handle the perspective correction.
You can add an `ArchVisCineCameraComponent` on any actor as required:

![ArchVis_Component_AddComponent](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Component_AddComponent_.jpg)

And then adjust the properties as needed:

![ArchVis_Component_ProjectionOffset](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Component_ComponentSettings_.jpg)

You can access and adjust the properties via Blueprint by referencing the `ArchVisCineCameraComponent`:

![ArchVis_Component_BPProjectionOffset](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Component_BPProperties.jpg)

## Properties

### CorrectPerspective (Hidden from UI)

Set to `True` to activate a 2-Point Perspective mode which corrects the vertical lines to ensure they are actually vertical. The strength of the correction can be adjusted via `CorrectionStrength`.

### CorrectionStrength

The Strength of the correction. Set to 0.0 to disable the correction and to 1.0 for it to be full strength.

CorrectionStrength of 0.0:

![CorrectionStrength of 0.0](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Actor_CorrectPerspective2_Focused.jpg)

CorrectionStrength of 0.25:

![CorrectionStrength of 0.0](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Actor_CorrectPerspective3_Focused.jpg)

CorrectionStrength of 0.5:

![CorrectionStrength of 0.0](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Actor_CorrectPerspective4_Focused.jpg)

CorrectionStrength of 0.75:

![CorrectionStrength of 0.0](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Actor_CorrectPerspective5_Focused.jpg)

CorrectionStrength of 1.0:

![CorrectionStrength of 0.0](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVis_Actor_CorrectPerspective6_Focused.jpg)

### Manual Correction (Shift)

The `Manual Correction (Shift)` of the Camera. Allows viewing beyond the screen while keeping the same projection and vanishing points.

### AllowRoll [Advanced Display]

Set to `True` to allow the camera to roll.

### MaxPitch [Advanced Display]

The Maximum Pitch of the Camera. The camera will not rotate beyond this angle. Need to be less than 90.

# ArchVisSceneCapture2D

An `ArchVis Scene Capture 2D` is a Scene Capture working with the capabilities of the `ArchVis Cine Camera`.  
It is actually composed of an `ArchVis Cine Camera Component` and an `ArchVis Scene Capture Component 2D`.
You can set it up the same way a regular `SceneCapture` by setting the `Texture Target` property to a `RenderTarget Asset`
It is still experimental at the moment.

# ArchVisSceneCaptureComponent2D

The `ArchVisSceneCaptureComponent2D` is an experimental `SceneCaptureComponent` working with an `ArchVisCamera`.
It works a bit differently than a regular `SceneCaptureComponent` as you have to link the camera to render via the `ArchVisCineCameraComponent`, or the `ArchVisCineCameraActor` properties, or by attaching the component directly to an `ArchVisCineCameraComponent`.  
