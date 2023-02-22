At some point, not sure the exact date but I believe sometime in 2021, ReoLink made a change to their firmware to support an ability to enable/disable specific ports/protocols. This has the unfortunate disadvantage of shifting the camera default to SSL only. This default configuration only works with the browser interface and the ReoLink client, and needs to be changed for 3rd party tools to work with cameras.

H265 - The 4K cameras use this profile for their main streams, which is incompatible with their RTMP implementation. This limits the main stream to RTSP, however many browsers do not support the H265 profile and cannot play the RTSP stream without conversion.

RTSP - This is the preferred/faster protocol for streaming, but has limited support in Home Assistant, usually need an RTSP to WebRTC proxy service to play correctly.

RTMP - all browsers handle this method for H264 streams, but it is a slower protocol and will require a few seconds before you can see video

MJPEG - this is basically Home Assistant making a stream from frequent capture requests to the camera, things will be slow, choppy, and will put a large load on the camera.

ONVIF:
Even though ReoLink IP cameras and NVRs support ONVIF, they are not certified, and only support a specialize subset of it. This subset is, currently (until the WebHook API is finished and fully supported) the only way to get push notifications from a camera/device. The only other approach is to constant poll the REST interface, which is far from ideal. However, their ONVIF implementation is not always reliable and can sometimes not fire on motion, or fail to fire on motion stop, or not fire correctly for multi-channel devices.