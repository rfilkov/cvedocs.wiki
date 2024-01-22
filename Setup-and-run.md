**How to run the demo scenes:**
1. Create a new Unity project (Unity 2023.2 or later, required by Sentis).
2. Open the 'Package Manager'-window in Unity editor, click the '+'-button, select 'Install package by name' from the menu and enter 'com.unity.sentis'. Then hit Enter or the 'Install'-button. This will install 'Sentis' - the Unity package for AI model inference.
3. Import this package into the Unity project.
4. Open ‘File / Build settings’ and switch to ‘PC, Mac & Linux Standalone’, Target architecture: 'Intel 64 bit'.
5. In 'Build settings' click the 'Player settings'-button and make sure the 'Color space' is set to 'Gamma'.
6. Please check if 'Direct3D11' is the first option in the ‘Auto Graphics API for Windows’-list setting, in 'Player Settings / Other Settings / Rendering'.
7. First off, please open and run a demo scene that contains body tracking from a subfolder of the 'ComputerVisionExamples/DemoScenes'-folder (e.g. AvatarDemo1-scene or OverlayDemo2-scene). Stand in front of the camera to calibrate. This is needed once, to estimate the camera intrinsic parameters.
8. Open and run a demo scene of your choice from a subfolder of the 'ComputerVisionExamples/DemoScenes'-folder. Short descriptions of all demo-scenes are available in the [online documentation](https://github.com/rfilkov/cvedocs/wiki/Demo-scenes).

**Current limitations:**
1. Because of the intensive GPU utilization, please currently use the package on desktop platforms only.
2. Please don't utilize the Linear color space in your project for now. It causes issues in AI model inferences.
3. If possible, please avoid tracking more than one user at the moment.