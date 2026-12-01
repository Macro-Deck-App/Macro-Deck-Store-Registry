## Picture shape, for a camera that does not describe its own picture

- New per-camera setting in **Advanced configuration**: **Picture shape** — Auto, 16:9, 4:3 or 1:1. Auto still trusts the stream, which is right for most cameras. When a camera sends no pixel aspect, or sends the wrong one, and the picture looks squeezed, set the shape and the plugin scales to it. It works for an RTSP camera and for an MJPEG camera, which is re-encoded for the purpose.
- A snapshot camera cannot be corrected yet: the setup flow now says so and points at the MJPEG or RTSP URL, instead of accepting a setting it would ignore.
- Measured on a 640x480 square-pixel stream carrying a 16:9 picture: Auto delivered 1280x960 with a 0.750 marker, a forced 16:9 delivers 1280x720 with 1.000.
- A sub stream that is 704x480 or 640x480 is the usual reason to reach for this. If the camera lets you raise the sub stream to 1280x720 in its own settings, that is the better fix: square pixels and a sharper picture.
- No vendor guessing: nothing assumes that a 704x480 frame is a squeezed 16:9 picture, because that would stretch a camera that really is 4:3. Auto stays strict and the setting is the answer.

**Full changelog:** https://github.com/dominic25/ItaiMarom.IpCameraPlugin/compare/v1.5.4...v1.5.5
