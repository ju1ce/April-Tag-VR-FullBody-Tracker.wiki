
Below are short descriptions of the parameters you can set.

When changing parameters, make sure that you press save or they will not take effect! While some changes will work immediately after saving, you may need to restart tracking for others (press the Start button on the camera tab to stop, then press Start again to start. You do not need to recalibrate playpace after doing this).

#### Ip or ID of camera:

If you have a webcam or OBS, this value will be a number, usually 0, 1, or more if you have more cameras connected. Best way to figure out the correct index of the camera is to try them: Type in 0, press save, go back to Camera tab, check preview camera and press Start/Stop camera. If the correct camera shows up, great, you can go to the next step! If not, repeat the process with 1, then 2 etc until you find it.

If you use IP Webcam, you should enter your IP address, the same one as you used in your browser but ending with /video. The field should look something like this: ```http://192.168.1.100:8080/video``` but with some diffrent numbers.

#### Camera API preference:

The API to use when opening camera. For USB cameras, you may want to set it to 700 (DirectShow), as it allows you to use Open camera settings parameter and set exposure manualy. For IP webcam, leave it at 0.

#### Number of trackers:

The number of trackers you wish to use. For full body, you have to use 3. You cannot use fullbody in VRchat with just 2! If you want to use owotrack for a hip tracker, you still want to use 3 here, just check Ignore tracker 0 to ignore the apriltag hip tracker.

#### Size of markers in cm:

Measure the size of your printed markers in cm, and input the value here. Measure the white square, like this:

![marker_measure](https://raw.githubusercontent.com/ju1ce/April-Tag-VR-FullBody-Tracker/master/images/marker_measure.png)

#### Rotate camera clockwise/counterclockwise:

This will flip the camera view 90° in wanted direction. This will enable you to stand closer to the camera, which is usefull if you dont have much space or you have a low resolution camera (640x480). If you use a PS eye, you should use this. You can also check both to rotate camera 180°.

#### Number of values for smoothing:

This parameter is now deprecated, as having it at more than 1 seems to not have any benefit. The algorithm uses a sliding window mean smoothing. This is the number of previous position values that will be used for the window. It ensures that tracking outliers are removed, but introduces some delay. 5 seems to be the best balance between delay and performance. In most cases, the value can be dropped to 3 to reduce latency.

#### Additional smoothing:

While the sliding mean does some smoothing, it is usually not enough to eliminate shaking. Aditional smoothing is done using a leaky integrator, with the formula: current_position = previous_position * value + tracked_position * (1-value).

What this means is that the parameter is between 0 and 1, 0 meaning only using tracking data without smoothing and 1 meaning using only previous data. Decreasing this parameter will increase the speed, but also increase shaking. Experiment with diffrent values to find the sweet spot.

#### Quad decimate:

This is the quality setting. The value can either be 1, 1.5, 2, 3 or 4. The higher is this value, the faster will the tracking be, but the range will decrease. It is dependant on the camera you use. In general, you will probably have to use 1 on 480p, 2 on 720p and 3 on 1080p. You can fine tune this parameter later based on the performance you are getting. (If you get high FPS, you can decrease it. If your trackers dont get detected well, increase it.)

#### Search window:

To increase performance, the algorithm only searches for trackers in a window around the position they were last seen in. This parameter sets the size of the window. Lowering this value will make the windows smaller, which makes the program run faster, but increases the chance you move the tracker outside the window which will cause it to not get tracked anymore.

The window is visualized with blue circles. The tracker must be inside at least one window or it will not be tracked.

#### Ignore tracker 0:

This will cause tracker 0 to not be tracked. Use this if you want to replace the hip tracker with a vive puck/owotrack. Keep number of trackers at 3.

#### Camera FPS:

The FPS of your camera. If you want to use a 60fps camera, set this to 60.

#### Camera width/height:

You can usually leave this on 0 and the program will automaticaly determine the correct width and height, but you may want to set it manualy to ensure camera opens at correct resolution.

On some cameras, and usually with OBS, the camera will be opened with the wrong resolution and aspect ratio. In that case, replace these values with the correct ones, probably 1280 x 720 or 1920 x 1080 in case of HD / Full HD.

#### Camera latency:

The latency of the camera you use. Will always be a very small value, in the range of 0-0.1. Setting this properly will reduce the delay of trackers, but can introduce some shakyness.

#### Open camera settings:

When you open your camera, having this checked will attempt to open the window for setting hardware parameters of camera. This can be used to set exposure on most cameras - set it to -8, or at least -7 if that is too dark.

Will only work if Camera API preference is set to 700!