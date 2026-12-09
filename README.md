# Hand Pixel Portal

A browser version of a TouchDesigner-style hand-tracking effect. Use your webcam and both hands:
your **two thumb tips and two index fingertips** become the four corners of a frame.
Pinch and pull your hands apart to stretch the frame. Everything inside it turns into
colourful, glitchy, pixelated noise.

Built with [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) and plain HTML canvas. There's no build step.

## Run it

The camera only works on `https://` or `localhost`, so serve the folder locally:

```bash
# option 1: Python
python -m http.server 8000
# option 2: Node
npx serve .
```

Then open http://localhost:8000 and click **Start camera**.

In VS Code you can also install the **Live Server** extension, right-click `index.html`, and choose **Open with Live Server**.

## Controls

| Key | Action |
|-----|--------|
| `M` | Switch effect (Rainbow noise / Thermal glitch / Acid bands) |
| `F` | Freeze the frame where it is |
| `[` / `]` | Smaller / bigger pixels |
| `B` | Toggle black or camera feed outside the frame |
| `H` | Hide the help panel |

## How it works

1. MediaPipe tracks 21 landmarks per hand. Landmarks 4 (thumb tip) and 8 (index tip) from both hands give 4 points.
2. The points are sorted around their centre so the shape never crosses itself, then smoothed to reduce jitter.
3. Each frame, the camera image is downscaled (one sample per "pixel"), and each sample's brightness is mapped to a vivid palette with flickering noise. Strong brightness edges are drawn yellow or red.
4. The result is scaled up without smoothing (for hard pixel edges) and clipped to the hand-drawn frame.
