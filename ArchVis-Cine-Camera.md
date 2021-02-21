# ArchVis Cine Camera

The `ArchVisCineCamera` gives more control on the Projection Offset which allows the creation of 2-Point Perspectives views.

With a regular `CineCamera`, note how the vertical lines of the buildings converge:

![with a CineCamera](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.FinalImage%20%5BArchi%5D.0090.jpeg)

With an `ArchVisCineCamera` and proper settings, note how the vertical lines of the buildings stay vertical:

![with a Cine Camera](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.FinalImage%20%5BArchi%5D.0240.jpeg)

## ArchVisCineCameraActor


### Creating a new ArchVisCineCameraActor

Via `Place Actors`:

![ArchVis_Actor_PlaceActors](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Actor_PlaceActors_.jpg)

Via `Create Camera Here`:

![ArchVis_Actor_CreateCameraHere](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Actor_CreateCameraHere_.jpg)

### Setting the `Projection Offset` to achieve a 2-Point Perspective:

Example with a camera having a `Pitch` of 15 degrees and no `Projection Offset`:

![ArchVis_Actor_ProjectionOffset1](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Actor_ProjectionOffset1_.jpg)


**To achieve a perfect 2-Point Perspective, the `ArchVisCineCamera` needs to be facing the horizon with no rotation on `Roll` and `Pitch`, and then adjust the `Projection Offset` to achieve the desired view, in this case a `Y Projection Offset` of `0.5`:**

![ArchVis_Actor_ProjectionOffset2](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Actor_ProjectionOffset2_.jpg)


## ArchVisCineCameraComponent

The `ArchVisCineCameraActor` relies on an `ArchVisCineCameraComponent` to handle the `Projection Offset`.
You can add an `ArchVisCineCameraComponent` on any actor as required:

![ArchVis_Component_AddComponent](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Component_AddComponent_.jpg)

An then adjust the `Projection Offset` as needed:

![ArchVis_Component_ProjectionOffset](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Component_ProjectionOffset_.jpg)

You can access and adjust the `Projection Offset` via Blueprint by referencing the `ArchVisCineCameraComponent`:

![ArchVis_Component_BPProjectionOffset](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_Component_BPProjectionOffset_.jpg)
