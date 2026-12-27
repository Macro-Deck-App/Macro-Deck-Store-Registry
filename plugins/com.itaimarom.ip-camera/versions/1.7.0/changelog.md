## HLS for RTSP cameras

RTSP cameras can now be served as live HLS alongside MJPEG. For a camera watched by a client that
plays HLS natively, the plugin remuxes its H.264 or H.265 stream with ffmpeg (`-c:v copy`, no
re-encoding, no audio) into fMP4 segments and serves them through Macro Deck's loopback relay.

Macro Deck's official clients ask for HLS on Safari, iPhone, iPad and the Android player. Desktop
browsers and the Windows app continue on MJPEG, and a client that cannot play HLS falls back to MJPEG
automatically.

## Choose HLS per camera

RTSP cameras have a new **HLS** option in Advanced configuration:

- **Prefer HLS** (default) offers HLS to clients that play it natively, with MJPEG as the fallback.
- **MJPEG only** turns HLS off for that camera.

Existing cameras keep HLS enabled after upgrading.

## See which transport is used

Each opened stream now logs `Opened HLS session for camera ...` or `Opened MJPEG session for camera ...`
at information level, so the Macro Deck log shows which path a device is using. The tile overlay and
the health view show an active HLS stream as LIVE.

## Things to know

- HLS is a stream copy and keeps the camera's native resolution and frame rate, so it uses more
  bandwidth than the scaled MJPEG picture. **Maximum width**, **Frames per second** and **Picture
  shape** apply to the MJPEG path.
- H.265 in HLS needs a client that supports HEVC.
- Snapshot and MJPEG cameras stay on MJPEG.
- HLS producers run in addition to the MJPEG pipeline only while HLS clients watch, stop 20 seconds
  after the last one leaves, and remove their temporary segment folder.
- ffmpeg is still required only for RTSP cameras.
