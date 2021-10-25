# Frequently Asked Questions


## Known Issues

### ArchVis Camera issues when Piloting in Editor

If you have issues piloting an `ArchVis Camera` in the Editor, ensure that the property `UseAdditiveOffset` is set to `false`.

Even if set to `false`, there are few instances where piloting the camera snaps backs to align to the horizon. This sometimes happens when both moving and rotating the camera at the same time. This is due to how the Editor handles the piloting of cameras and cannot be easily fixed.  
If this happens, you could rotate back the view into position without moving the camera, or you could temporary turn `CorrectPerspective` to `false` while properly locating the camera, before turning it back on again.

### Camera Shake (or anthing using `AdditiveOffset`) not working

If you intend to use `Camera Shakes` or anything affecting the `AdditiveOffset` of the `ArchVis Camera`, ensure that the property `UseAdditiveOffset` of the `ArchVis Camera Component` is set to `false`.   
It is set to `true` by default as it makes piloting in the Editor easier.

### NearClippingPlane

There is currently no easy way to handle the `Near Clipping Plane` apart from modifying the global one. If multiple cameras are seen at the same time which alters the `Near Clipping Plane`, they will all have the same one regardless of their specific values.

If you have any issue with the `Near Clipping Plane`, you can turn `Automatic Near Clip Plane Handling` to `false` and please report it.

### Packaged Game does not start

I had issues when testing the plugin on a new Blueprint project which was working great in Editor but the Packaged Build just didn't start.
It appears that the Unreal project needs to be a C++ Project for it to work.

If you have a Blueprint Project, follow these instructions (assuming you have an IDE such as Visual Studio Community installed):  
- In Unreal Engine, with your project open, click `File (menu) > New C++ Class`. We don't really need this class but creating it will allow the project to compile C++. Leave `None` as parent, you can leave the default name `MyClass`, and click `Create Class`.
- Once the class is created, we need to compile the project. Open the project in your IDE by clicking `File > Open Visual Studio` and change your configuration from `Development Editor` to `Development` or `Shipping` depending on what you need. You can now build by clicking `Build (menu) > Build Solution` in Visual Studio.
- Everything should now be setup properly and you can package your project in the Engine by clicking `File > Package Project > *Your Platform*`