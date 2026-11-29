# X11 DRI setup; VA-API, and browsers setup with hardware acceleration.

## Install: mesa-libclc

 * This is required for GALLIUM drivers: iris, llvmpipe and softpipe
 * Also required for VULKAN intel driver

*This is now a base dependency as of November 1st, 2026*

## Configure xorg:

### Intel

#### Enable intel driver with TearFree:

**Use Intel driver ONLY if you are using "legacy" Generation 2 (from 2002-2003); models: 830M, 845G, 852GM, 855GM, 865G. Otherwise, skip to next section for the modsetting driver.**

```bash
cat << EOF > /etc/X11/xorg.conf.d/20-intel.conf
Section "Device"
    Identifier  "Intel Graphics"
    Driver      "intel"
    Option      "TearFree" "true"
    Option      "AccelMethod"  "sna"
    #Option     "DRI" "2"            # DRI3 is default
EndSection
EOF
```
The "SandyBridge New Acceleration" (`sna`) is supposed to work, otherwise switch the `AccelMethod` to `uxa` (UMA Acceleration Architecture). You might also need to use `DRI` to version 2, as version 3 is the default.

*Why this is considered legacy? Because xf86-video-intel is barely mantained and could be replaced by modsetting driver (included in xorg-server) for cards newer over the last 20 years.*

#### Forcing the Modesetting Driver in xorg:

This forces the modsetting driver with DRI 3

```bash
cat << EOF > /etc/X11/xorg.conf.d/20-mosetting.conf
Section "Device"
    Identifier "modesetting"
    Driver "modesetting"
    # Commenting the below out makes no difference
    Option "DRI" "3"
    Option "TearFree" "true"
EndSection
EOF
```

## VA-API

### Installation

 * base libva: `libva`
 * Intel GPUs: `intel-media-driver` (and `gmmlib` as a dependency) or `libva-intel-driver`.
  * You probably want to use `intel-media-driver` as it provides iHD driver over the old i965. Use only i965 (`libva-intel-driver`) if your video card is one of the below:
   * Pre-Core Series (GMA). Intel GMA X4500HD and G45 Express chipsets.
   * 1st Generation (Westmere / Clarkdale / Arrandale). Original Intel HD Graphics (2010 Core i3/i5/i7 series).
   * 2nd Generation (Sandy Bridge). Intel HD Graphics 2000 and 3000.
   * 3rd Generation (Ivy Bridge). Intel HD Graphics 2500 and 4000.
   * 4th Generation (Haswell). Intel HD Graphics 4200, 4400, 4600, 5000, Iris 5100, and Iris Pro 5200.
 * AMD Radeon GPUs: Is provided through Mesa driver provided Gallium.
 * Nvidia GPUs: Nvidia is supported by the `xorg-xf86-video-nouveau` driver provided by Gallium. nvidia driver + nvidia-vaapi-driver (https://github.com/elFarto/nvidia-vaapi-driver/) is good if you're OK with the propietary driver and willing to build yourself.

### Browser configuration:

#### Environment variables:

* Configure the libva API driver `LIBVA_DRIVER_NAME` (nvidia / iHD / i965 / radeonsi). This is only required for nvidia, as nvidia supports their own effort (VDPAU).
* Disable Firefox's RDD: `MOZ_DISABLE_RDD_SANDBOX=1`.
* Set `MOZ_X11_EGL=1` to enable EGL in Firefox in Xorg instead of GLX.

#### Firefox settings:

* If you see color distortion or corruption during video playback on AMD: `allow_rgb10_configs = false`.
* Forces VA-API video decoding on all GPUs, including NVIDIA: `media.hardware-video-decoding.force-enabled = true`.
* Ensures FFmpeg runs inside the RDD process (this is enabled by default in modern builds, but just in case): `media.rdd-ffmpeg.enabled = true`.
* Forces the EGL backend on X11 (nvidia-vaapi-driver and DMA-BUF requires this): `gfx.x11-egl.force-enabled = true`.
* Forces DMA-BUF surface sharing if Firefox disables it on your driver/compositor combo: `widget.dmabuf.force-enabled = true`.
* Set to false if deploying to older GPUs lacking hardware AV1 decode so sites serve VP9 or H.264 instead of falling back to CPU (this is optional): `media.av1.enabled = false`.

All above can be done with:
```bash
cat << EOF > /usr/lib/firefox/defaults/pref/vaapi.js
pref("media.hardware-video-decoding.force-enabled", true);
pref("gfx.x11-egl.force-enabled", true);
pref("widget.dmabuf.force-enabled", true);
EOF
```

Please add `media.rdd-ffmpeg.enabled` and `media.av1.enabled` if you need to.

#### Chrome/Chromium flags:

In recent versions of Chrome, Harward acceleration works from the get-go if VA-API is properly setup.

## Test VA-API:

* System Level: Use the following to test the VA-API: `vainfo` (or `LIBVA_DRIVER_NAME=nvidia vainfo`) and confirm it lists VAEntrypointVLD profiles for H.264, VP9, or AV1 without initialization errors.

* Firefox: Open about:support, scroll to **Media -> Codec Support Information**, and confirm hardware decoding shows as supported for H264/VP9/AV1 (and **Compositing** under Graphics shows WebRender, not WebRender (Software)).

* Chrome: Play a video, open `chrome://media-internals` (or `chrome://gpu`), and verify `video_decoder` reports `GpuVideoDecoder` / `VaapiVideoDecoder` rather than `FFmpegVideoDecoder`.
