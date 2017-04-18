Welcome to the PlaceViewer wiki!
# Requirements
The PlaceViewer is currently built for Windows. It's a Unity project, so it could work on another platform with a pretty trivial bit of change. I'm currently relying on System.Windows.Forms for the FolderDialog browser in the ImageProcessor. It's easy enough to just hardcode a folder path if you're building the project out of Unity.

The controls are built for the Occulus Touch, but theoretically any 6 DOF VR controls would work. I don't have a way to test that though, because I only own an Occulus.

# How to use the PlaceViewer:
The source data is 54 mb of pixel diffs that need to be baked into 87 gigs of PNG data. The scene "imageProcessingScene" makes the bake. Run that executable, select a folder where you want to write the data, and then wait for the progress bar to get to 100%.

Once the data is written out, run the main scene in VR. If you gaze directly at your controllers, you'll see tooltips of what the buttons do. Have fun!

# How to Build the PlaceViewer
The PlaceViewer was built in Unity 4.6. The project consists of the main scene, and "imageProcessingScene" which bakes the source data into data appropriate for the main viewer scene. Either scene can be run in Unity and edited to your liking.