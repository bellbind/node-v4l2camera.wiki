# About V4L2

Video4Linux2 (V4L2) is a Linux kernel API for streaming video/audio devices.

For accessing devices, program codes only use `ioctl()` and `mmap()` 
which params are the structs and the constants defined in `linux/video4linux.h`.

For example, to get a captured frame is like:

-`open` device files
- setup device with `ioctl`
- prepare `mmap`ed areas on deriver for captured frames with `ioctl`
- share `mmap`ed areas by querying with `ioctl`
- `poll` (or `select`) device to capture
- query the current frame `mmap`ed area with `ioctl`
- copy the frame pixel data from `mmap`ed area to user memories

# About UVC

UVC is common class of USB Video. e.g. 

- USB Webcam
- Face cam upon the laptop PC display.

The UVC driver supports YUYV formats for frame pixels at least.

# About YUYV pixel format

YUYV represents each horizontal two pixels to 4-byte as `[Y0, U, Y1, V, ...]`.

- The left pixel RGB calculated by Y0, U, V
- The Right pixel RGB calculated by Y1, U, V

Note: Pixel formats are not included info of width and height.
For building bitmap from a frame, it also required width and height information.



