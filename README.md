# ffmpeg-build

Build FFmpeg for macOS ARM (Apple Silicon) via GitHub Actions.

## Overview

This repository contains a GitHub Actions workflow that compiles FFmpeg from source on macOS ARM with a comprehensive set of external libraries.



## Configuration

The formula passes a broad set of `./configure` flags including static build settings:

```
--disable-shared
--enable-static
--pkg-config-flags=--static
--enable-gpl
--enable-libdav1d
--enable-libharfbuzz
--enable-libmp3lame
--enable-libopencore-amrnb
--enable-libopencore-amrwb
--enable-libopenjpeg
--enable-libopus
--enable-libsoxr
--enable-libspeex
--enable-libtheora
--enable-libvidstab
--enable-libvmaf
--enable-libvorbis
--enable-libvpx
--enable-libwebp
--enable-libx264
--enable-libx265
--enable-libxml2
--enable-libxvid
--enable-libzimg
--enable-libzmq
--enable-version3
```


## Local build

On Apple Silicon macOS, install Homebrew and the Xcode Command Line Tools before running make:

```bash
git clone https://github.com/kmaddock/ffmpeg-build.git
cd ffmpeg-build

brew install pkg-config nasm yasm autoconf automake libtool cmake meson ninja python-setuptools rust
make -j$(sysctl -n hw.ncpu) NIGHTLY=1

# Verify
./workspace/bin/ffmpeg -version
./workspace/bin/ffprobe -version
./workspace/bin/ffmpeg -buildconf
otool -L ./workspace/bin/ffmpeg
```
