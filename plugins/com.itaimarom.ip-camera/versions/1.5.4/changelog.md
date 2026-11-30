## Move distance and the stretched picture

- A move action and the tile arrows can choose how far the camera moves: **Move amount** (1-10) on Move camera left/right/up/down, and **Arrow step** on a camera widget, the camera wall and the camera window. An ONVIF camera now moves for 120 ms per unit and then stops itself, so it no longer keeps panning until you press Stop.
- Fixed the stretched picture reported for Amcrest and Dahua cameras. Their sub stream is a 640x480 or 704x480 frame whose pixel aspect makes it a 16:9 picture; the tile now scales to the stream's own display aspect instead of squeezing it. A test covers the delivered shape for six camera shapes.
- Fixed cameras that stayed offline on ffmpeg 9. The JPEG encoder refused the stream's limited-range pixels and wrote no frames at all; the plugin now asks for full-range pixels.
- Checked on a live tile: the marker measures 1.0046 where the old build gave 0.75.

**Full changelog:** https://github.com/dominic25/ItaiMarom.IpCameraPlugin/compare/v1.5.2...v1.5.4
