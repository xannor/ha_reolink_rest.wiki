Firmware: v3.2.0.218_23020151 and earlier

The ONVIF controller for this NVR only sends notifications when the camera attached to channel 0 notifies. This means if a camera on any other channel record motion, no notification is sent to the integration.

This was first reported in the "official" integration in Home Assistant: https://github.com/home-assistant/core/issues/87511
According to that thread, there is a fix, though at this time (Feb 22 2023) it is still in beta.