Welcome to the PlaceViewer wiki!
# Requirements
The PlaceViewer is currently built for Windows. It's a Unity project, so it could work on another platform with a pretty trivial bit of change. I'm currently relying on System.Windows.Forms for the FolderDialog browser in the ImageProcessor. It's easy enough to just hardcode OutputFolder in BakingScript.cs and MainViewerScript.cs if you want to work around that problem.

The controls are built for the Occulus Touch, but theoretically any 6 DOF VR controls would work. I don't have a way to test that though, because I only own an Occulus.

# How to Build the PlaceViewer
The PlaceViewer was built in Unity 4.6. The project consists of a scene called "MainScene," where the magic happens, and "BakingScene" which bakes the source data into data appropriate for the main viewer scene.

# How to use the PlaceViewer:
The source data is 54 mb of pixel diffs that need to be baked into 87 gigs of PNG data. The scene "BakingScene" bakes the data out. Run that scene, select a folder where you want to write the data, and then wait for the progress bar to get to 100%.

Once the data is written out, run "MainScene" in VR. If you gaze directly at your controllers, you'll see tooltips of what the buttons do. Have fun!
