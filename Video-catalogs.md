# Video catalogs

* https://docs.google.com/spreadsheets/d/1bboTohF06r-fafrImTExAPqM9m6h2m2lgJyAkQuYVJI/edit?usp=sharing
* https://ahaan.co.uk/article/top_stories/two-ways-apple-tv-screensaver-on-android-tv
* https://bzamayo.com/watch-all-the-apple-tv-aerial-video-screensavers
  * https://bzamayo.com/extras/apple-tv-screensavers.json

## Resolutions and quality levels

* Resolution
  * 1080p (2K, `1920x1080`)
  * 4K (`3840x2160`)
* Color space
  * SDR (`hvc1` codec for HEVC videos)
  * HDR (`dvh1` codec for HEVC videos, Dolby Vision)
* Codecs
  * HEVC (`hvc1` and `dvh1`)
  * H264 (`avc1`)

## Video details

Video: "Red Sea Coral"

### 1080p H.264

```console
$ ffprobe -hide_banner RS_A008_C010_SDR_20191218_SDR_2K_AVC.mov
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'RS_A008_C010_SDR_20191218_SDR_2K_AVC.mov':
  Metadata:
    major_brand     : qt  
    minor_version   : 0
    compatible_brands: qt  
    creation_time   : 2019-12-19T05:07:53.000000Z
  Duration: 00:04:01.04, start: 0.000000, bitrate: 10074 kb/s
    Stream #0:0(und): Video: h264 (High) (avc1 / 0x31637661), yuv420p(tv, bt709), 1920x1080 [SAR 1:1 DAR 16:9], 10071 kb/s, 29.97 fps, 29.97 tbr, 30k tbn, 60k tbc (default)
    Metadata:
      creation_time   : 2019-12-19T05:07:53.000000Z
      handler_name    : Core Media Video
      encoder         : H.264
```

### 1080p

```console
$ ffprobe -hide_banner RS_A008_C010_SDR_20191218_SDR_2K_HEVC.mov
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'RS_A008_C010_SDR_20191218_SDR_2K_HEVC.mov':
  Metadata:
    major_brand     : qt  
    minor_version   : 0
    compatible_brands: qt  
    creation_time   : 2019-12-19T09:52:14.000000Z
  Duration: 00:04:01.04, start: 0.000000, bitrate: 6143 kb/s
    Stream #0:0(und): Video: hevc (Main 10) (hvc1 / 0x31637668), yuv420p10le(tv, bt709), 1920x1080 [SAR 1:1 DAR 16:9], 6140 kb/s, 29.97 fps, 29.97 tbr, 30k tbn, 30k tbc (default)
    Metadata:
      creation_time   : 2019-12-19T09:52:14.000000Z
      handler_name    : Core Media Video
      encoder         : H.265
```

* On Philips 6000 series TV with Android 8: plays correctly.
* On Nokia 5.3 (Android 10): plays correctly.
* On Sony Xperia Tablet Z3 Compact (SGP611, Android 6): HEVC codec is not supported.

### 1080p HDR

```console
$ ffprobe -hide_banner RS_A008_C010_HDR_20191218_HDR_2K_HEVC.mov
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'RS_A008_C010_HDR_20191218_HDR_2K_HEVC.mov':
  Metadata:
    major_brand     : qt  
    minor_version   : 0
    compatible_brands: qt  
    creation_time   : 2019-12-19T12:15:28.000000Z
  Duration: 00:04:01.04, start: 0.000000, bitrate: 12520 kb/s
    Stream #0:0(und): Video: hevc (Main 10) (dvh1 / 0x31687664), yuv420p10le(tv), 1920x1080 [SAR 1:1 DAR 16:9], 12517 kb/s, 29.97 fps, 29.97 tbr, 30k tbn, 29.97 tbc (default)
    Metadata:
      creation_time   : 2019-12-19T12:15:28.000000Z
      handler_name    : Core Media Video
      encoder         : H.265
```

On Philips 6000 series TV with Android 8:
* built-in player: says unsupported format
* VLC: plays in wrong colors (like on VLC on Ubuntu 20.04)
* MX player: plays in wrong colors (like VLC)
* KODI: plays chaotic colored squares

### 4K

```console
$ ffprobe -hide_banner RS_A008_C010_SDR_20191218_SDR_4K_HEVC.mov
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'RS_A008_C010_SDR_20191218_SDR_4K_HEVC.mov':
  Metadata:
    major_brand     : qt  
    minor_version   : 0
    compatible_brands: qt  
    creation_time   : 2019-12-19T09:52:14.000000Z
  Duration: 00:04:01.04, start: 0.000000, bitrate: 12352 kb/s
    Stream #0:0(und): Video: hevc (Main 10) (hvc1 / 0x31637668), yuv420p10le(tv, bt709), 3840x2160 [SAR 1:1 DAR 16:9], 12349 kb/s, 29.97 fps, 29.97 tbr, 30k tbn, 30k tbc (default)
    Metadata:
      creation_time   : 2019-12-19T09:52:14.000000Z
      handler_name    : Core Media Video
      encoder         : H.265
```

On Philips 6000 series TV with Android 8: plays correctly, the visual quality is better than with 1080p.

### 4K HDR

```console
$ ffprobe -hide_banner RS_A008_C010_HDR_20191218_HDR_4K_HEVC.mov
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'RS_A008_C010_HDR_20191218_HDR_4K_HEVC.mov':
  Metadata:
    major_brand     : qt  
    minor_version   : 0
    compatible_brands: qt  
    creation_time   : 2019-12-19T12:15:28.000000Z
  Duration: 00:04:01.04, start: 0.000000, bitrate: 25207 kb/s
    Stream #0:0(und): Video: hevc (Main 10) (dvh1 / 0x31687664), yuv420p10le(tv), 3840x2160 [SAR 1:1 DAR 16:9], 25204 kb/s, 29.97 fps, 29.97 tbr, 30k tbn, 29.97 tbc (default)
    Metadata:
      creation_time   : 2019-12-19T12:15:28.000000Z
      handler_name    : Core Media Video
      encoder         : H.265
```

On Philips 6000 series TV with Android 8:
* built-in player: says unsupported format
* VLC: plays in wrong colors (like on VLC on Ubuntu 20.04)