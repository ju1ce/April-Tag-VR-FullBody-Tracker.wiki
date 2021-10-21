## The trackers lose tracking during movement

This is caused by motion blur of the camera. When a tracker moves, its edges get blurred, which causes detection to fail. To prevent this, you need to reduce the exposure of the camera. Refer to the [Connecting a camera](https://github.com/ju1ce/April-Tag-VR-FullBody-Tracker/wiki/Connecting-a-camera) page for more detailed instructions.

## The trackers have huge (around 1 second) delay

Refer to the The trackers lose tracking during movement issue above. Since trackers arent detected while moving, and will only be redetected when you stop, it will feel like they have huge delay.