A ps3 eye might be a bit low resolution, but is still a great and cheap 60fps camera that can work well, although with a slightly lower range.

## 1. Using the PS EYE ApriltagTrackers branch

The best way to use the PS Eye cameras is using [this](https://github.com/LosWheatleynDew/April-Tag-VR-FullBody-Tracker/releases/tag/v0.6.3-pseye) branch of ATT. This will enable you to directly connect to any ps eye without the need for any other dependencies.

To use it, install it the same way as regular ApriltagTrackers. In params, set camera API to 2300, and set ID to 0. The ps eye should now open when you press Start/stop camera!

Note that the branch is a bit finicky and may sometimes not work for no real reason. Possible fixes if trying to open the camera throws any errors are:
- Restart ApriltagTrackers. Some actions, such as opening the ps eye with api 0, will cause api 2300 to no longer work, fixable only with a restart.
- Try a diffrent USB port. Or sometimes just replug the PS Eye out and back in. It can be picky sometimes.
- Install the PS Eye universal driver, linked below. Should not be necesary, but some people still reported it didnt work without it.

To change exposure and gain, use the parameters in the params window. Both go from 0-255. Opening camera settings parameter will not work.

## 2. Using the PS EYE universal driver

While simpler, this will allow only one ps eye to be connected at a time and you wont be able to change gain and exposure. For this, simply download the ps eye driver from [here](https://github.com/jkevin/PS3EyeDirectShow/releases), and install it. After that, the PS Eye will behave same as regular webcam.