Protocols
Most of the camera's support two streaming protocols, RTSP and RTMP. The Home Assistant Camera integration also supports a third method, which uses frequent screen captures from the device as a MJPEG stream. This method is not recommended because of the load it puts on the camera. 

The RTMP protocol is limited to the H264 codec, so it not supported on the 8MP+ cameras.
The RTSP protocol can do H264 or H265.

Home Assistant only supports H264 for RTMP, and has limited RTSP support. Most RTSP to WebRTC proxies only support H264.

Newer firmware allows the disabling of the RTMP and RTSP protocols in the Network settings/port settings of the camera, if they are disabled the integration will not be able to pull any images from the camera.

![image](https://user-images.githubusercontent.com/2722473/198112559-f8a2bcdd-f50e-4007-b3c3-19621f80bb04.png)
![image](https://user-images.githubusercontent.com/2722473/198112840-af62dd3c-dcc2-452f-a644-929a41b62dc3.png)


Streams
Most of the camera's support two to three streams. the sub 8MP cameras support a main stream and a sub stream with the sub stream being a lower resolution. The 8MP also support an Ext stream, with the ext stream equivalent to a sub 8MP camera's sub stream, and the sub stream equivalent to a sub 8MP camera's main stream.

