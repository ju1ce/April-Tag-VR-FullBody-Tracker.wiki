Hi

Assuming you have a VR headset and a computer, you will also need a camera and trackers. 

AprilTag Trackers program runs on CPU and uses one thread, so this may be a problem for some older CPUs, but you can always try it.

## Camera
You can use a webcam or your phone. If using a phone you will also need an app that captures video and sends it to your computer, there are some apps listed in [Phone software list](https://github.com/ju1ce/April-Tag-VR-FullBody-Tracker/wiki/Phone-software-list). If using a webcam, you can check for more details in [Webcams](https://github.com/ju1ce/April-Tag-VR-FullBody-Tracker/wiki/Webcam-list).

## Tracker frame
You need to make a tracker frame for each tracked point, so if you only want to track your legs, you will need to make 2, one for each leg. If you want to track legs and hips, you will need 3 trackers, and so on.

You need to make sturdy tracker frame that does not bend and stays at a fixed angle relative to each other. 
- The most basic way to make tracker frame is to use some cardboard and hot glue. More detailed steps on how to make one are in [Cardboard tracker](...), but you are free to make it however you want. 
- Another way is to 3D print the frame, some examples are in [3D printed tracker](). 
- You can use whatever other materials you want though, there were even some trackers made from Lego.

Usually the hip tracker is a little bit tricky to make, since it has to be rigid, which can be uncomfortable, especially if you want to make it track for 360°. In that case you can use OwOTracker for hips.

For inspiration on how others have made their trackers you can check #user-examples channel in Discord.

## Markers
On each tracker there are multiple markers. How many depends on how well you want them to track, if you have markers only in the front, they will not be seen when turning around and you will lose tracking.

For each tracker you need other AprilTag markers.

