# face-mosaic

**Blur/mosaic faces in photos entirely in your browser — photos never leave your device.**

👉 **Try it now: https://junstellar.github.io/tools/face-mosaic/**

When you post a photo to social media or a blog, you often need to hide the faces of other people in the shot. That usually means installing an app or uploading the photo to some unknown website — and **uploading face photos to someone else's server** feels wrong. So I built a tool where **the photo never leaves your browser at all**.

> Background story (Korean): [Blur faces in the browser, no server needed](https://junstellar.github.io/p/face-mosaic/)

## How It Works

The key to finding faces without a server is **on-device AI**. Google's [MediaPipe Face Detector](https://developers.google.com/mediapipe) model (~200KB) runs directly in your browser:

1. The photo is drawn onto a canvas
2. Face locations are detected inside the browser
3. The chosen effect is applied to those regions

All of this happens on your machine. **The photo is never transmitted to any server.**

## Features

- 4 masking styles: **mosaic · blur · black box · emoji (😀🐱⭐)**
- Sliders for effect strength and mask area
- Missed a face? **Drag with the mouse to add a region manually**; click a wrong detection to remove it
- Download the result as PNG

## Use / Deploy

No build step — [`index.html`](index.html) is the whole thing.

```
# Run locally: just open index.html in a browser
# (the MediaPipe model is fetched from a CDN on first load)

# Host it yourself: copy the single file to any static hosting
```

## How It Was Made

This tool was **built with Claude Code**. Even without much coding experience, you can get this far just by asking conversationally: "build me a web page that mosaics faces in photos." From a security standpoint, building your own tool is the safest option of all.

## License

MIT
