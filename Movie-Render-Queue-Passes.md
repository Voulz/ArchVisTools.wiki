# [ArchVis] Deferred Rendering Passes

As the default `Deferred Rendering Passes` do not work with the `ArchVisCineCamera`, some `[ArchVis] Deferred Rendering Passes` were created to give the same type of output while also handling the `Projection Offset` of the `ArchVisCineCamera`.

![[ArchVis] Deferred Rendering Passes](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_MRQ_Deferred%20Rendering1_.jpg)

For the output to work properly, either delete or deactivate the default `Deferred Rendering Pass`:

![Delete or deactivate the default Deferred Rendering Pass](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_MRQ_Deferred%20Rendering2_.jpg)

## Common Settings

All the `[ArchVis] Deferred Rendering Passes` have these common settings:

![Common Settings](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/ArchVis_MRQ_Deferred%20Rendering3_.jpg)

### Override Near Clip Plane

This allows you to override the `Near Clip Plane` distance, which is really useful for some interior shots or some small camera angles.  
You can try it in the editor, by changing the `Near Clip Plane` value either in `Project Settings > Engine - General Settings > Settings > Near Clip Plane` for your project defaults, or use the command `r.SetNearClipPlane`. Sadly, these will not be carried over in Movie Render Queue, reason why I added this setting.  
Will use the default Engine value if set to -1.0.

### [Advanced] Auto Axis Flipping

Movie Render Queue handles the projection matrices a bit differently than in game or in the editor, so the `Projection Offset` values need to be flipped in some circumstances that I am not sure of. Setting this to `auto` will try to flip it correctly but, if it ends up opposite to where it is supposed to be, you can uncheck it and manually adjust which axis is flipped with the 2 options below.  
If you end up needing to change this option, please contact me via the [Issues](https://github.com/Voulz/ArchVisTools/issues) page to make it work by default.


### [Flip Y Projection Offset]

You can change if the `Y Projection Offset` value is flipped or not. The default value represent the value believed to be right.  
If you end up needing to change this option, please contact me via the [Issues](https://github.com/Voulz/ArchVisTools/issues) page to make it work by default.

### [Flip X Projection Offset]

You can change if the `X Projection Offset` value is flipped or not. The default value represent the value believed to be right.  
If you end up needing to change this option, please contact me via the [Issues](https://github.com/Voulz/ArchVisTools/issues) page to make it work by default.

### [Debug]

Print some debug information in the console, should only be useful if the Projection Offset is not handled correctly.


## [ArchVis] Deferred Rendering

Same as a regular `Deferred Rendering Pass` but handles the `Projection Offset` of an `ArchVisCineCamera`.

Example with a regular `CineCamera` and a `Deferred Rendering Pass`:

![CineCamera Final Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.FinalImage%20%5BArchi%5D.0090.jpeg)

With an `ArchVisCineCamera` properly set up and an `[ArchVis] Deferred Rendering Pass` (note how the vertical lines stay vertical):

![ArchVisCineCamera Final Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.FinalImage%20%5BArchi%5D.0240.jpeg)


## [ArchVis] Deferred Rendering (Unlit)

Same as a regular `Deferred Rendering (Unlit) Pass` but handles the `Projection Offset` of an `ArchVisCineCamera`.

Example with a regular `CineCamera` and a `Deferred Rendering (Unlit) Pass`:

![CineCamera Unlit Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.Unlit%20%5BArchVis%5D.0090.jpeg)

With an `ArchVisCineCamera` properly set up and an `[ArchVis] Deferred Rendering (Unlit) Pass` (note how the vertical lines stay vertical):

![ArchVisCineCamera Unlit Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.Unlit%20%5BArchVis%5D.0240.jpeg)


## [ArchVis] Deferred Rendering (Detail Lighting)

Same as a regular `Deferred Rendering (Detail Lighting) Pass` but handles the `Projection Offset` of an `ArchVisCineCamera`.

Example with a regular `CineCamera` and a `Deferred Rendering (Detail Lighting) Pass`:

![CineCamera Detail Lighting Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.DetailLightingOnly%20%5BArchVis%5D.0090.jpeg)

With an `ArchVisCineCamera` properly set up and an `[ArchVis] Deferred Rendering (Detail Lighting) Pass` (note how the vertical lines stay vertical):

![ArchVisCineCamera Detail Lighting Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.DetailLightingOnly%20%5BArchVis%5D.0240.jpeg)


## [ArchVis] Deferred Rendering (Reflections Only)

Same as a regular `Deferred Rendering (Reflections Only) Pass` but handles the `Projection Offset` of an `ArchVisCineCamera`.

Example with a regular `CineCamera` and a `Deferred Rendering (Reflections Only) Pass`:

![CineCamera Final Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.ReflectionsOnly%20%5BArchVis%5D.0090.jpeg)

With an `ArchVisCineCamera` properly set up and an `[ArchVis] Deferred Rendering (Reflections Only) Pass` (note how the vertical lines stay vertical):

![ArchVisCineCamera Final Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.ReflectionsOnly%20%5BArchVis%5D.0240.jpeg)


## [ArchVis] Deferred Rendering (Path Tracer)

Same as a regular `Deferred Rendering (Path Tracer) Pass` but handles the `Projection Offset` of an `ArchVisCineCamera`.

Example with a regular `CineCamera` and a `Deferred Rendering (Path Tracer) Pass`:

![CineCamera Final Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.PathTracer%20%5BArchVis%5D.0090.jpeg)

With an `ArchVisCineCamera` properly set up and an `[ArchVis] Deferred Rendering (Path Tracer) Pass` (note how the vertical lines stay vertical):

![ArchVisCineCamera Final Image](https://github.com/Voulz/ArchVisTools/blob/main/Wiki/Screenshots/Originals/ArchVisCameraDemo.PathTracer%20%5BArchVis%5D.0240.jpeg)