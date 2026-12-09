# Gesture Detection Calculator

A real-time, webcam-based calculator controlled by hand gestures, running entirely in the browser.
It offers two recognition modes that can be compared side by side:

1. **ML mode:** a hand-gesture image classifier trained with Google Teachable Machine (TensorFlow.js).
2. **Classical mode:** a digital image processing pipeline written with OpenCV.js (no training involved).

---

## 1. Features

- Live webcam gesture recognition with on-screen calculator (addition, subtraction, multiplication).
- **ML mode:** digits 0-9 and the operators +, -, x, = recognised from gestures.
- **Classical mode:** finger counting (0-5) using image processing; operators via on-screen buttons.
- **Processing-stages view:** shows the region of interest, skin mask, cleaned mask and contour/hull/defects live.
- **Tunable parameters:** sliders for the Cr/Cb skin thresholds and the convexity-defect depth.
- **Debouncing:** a gesture registers only after 5 stable frames, and the hand must be removed briefly before the next gesture, to prevent repeated or accidental input.
- **Built-in accuracy test:** record predicted vs actual digits and compare both modes.

## 2. Classical image processing pipeline

The hand must be placed inside the green box shown on the camera view.

| Step | Operation | Purpose |
|---|---|---|
| 1 | Region of interest (ROI) crop | Limit processing to the hand area and exclude the face |
| 2 | Gaussian blur (5x5) | Noise removal |
| 3 | RGB to YCrCb conversion | Separate brightness (Y) from colour (Cr, Cb) so skin detection is less sensitive to lighting |
| 4 | Thresholding (`inRange`) on Cr and Cb | Binary skin mask |
| 5 | Morphological opening, then closing (elliptical 5x5 kernel) | Remove small specks, then fill small holes |
| 6 | Largest contour (`findContours`) | Select the hand and ignore smaller blobs |
| 7 | Convex hull and convexity defects | Find the gaps between fingers |
| 8 | Defect filtering (angle < 90 degrees, depth above a threshold) | Keep only real finger gaps |
| 9 | Finger count = valid gaps + 1 | Gesture 1-5 |
| 10 | No gaps: bounding-box aspect ratio | Decide between 0 (fist) and 1 (one finger), a heuristic |

Default skin range: Cr 135-180, Cb 85-135 (a common starting range; adjust with the sliders for your lighting and skin tone).

## 3. ML mode

- Model trained with Google Teachable Machine on images of the gestures captured with a webcam.
- Loaded in the browser with TensorFlow.js and the `@teachablemachine/image` library.
- A prediction is accepted only if its confidence is at least 0.85.

## 4. Technologies

- HTML, CSS, JavaScript (single page, no build step)
- [OpenCV.js](https://docs.opencv.org/4.10.0/) for the classical pipeline
- [TensorFlow.js](https://www.tensorflow.org/js) 1.3.1 and Teachable Machine image library 0.8 for ML mode

## 5. How to use

1. Click **Start Camera** and allow camera access.
2. Choose a mode: **ML** or **Classical**.
3. Show a number gesture, then an operator, then the second number, then "=".
4. Remove your hand briefly before repeating the same gesture.
5. **Clear** clears the current calculation; **Reset** also resets the gesture detector.

In classical mode, keep your hand inside the green box, keep your face and other skin-coloured objects outside it, and use a plain background with even lighting.

## 6. Run locally

Browsers only allow camera access on `https://` pages or on `localhost`, so do not open the file by double-clicking it.

```bash
git clone https://github.com/Nivyasudeesh/Gesture-calculator.git
cd Gesture-calculator
python -m http.server 8000
```

Then open http://localhost:8000 in Chrome or Edge.

**Optional, for reliability:** download `opencv.js` and put it next to `index.html`, then change the script tag to `<script async src="opencv.js" onload="cvLoaded()"></script>`. To host the ML model yourself, export it from Teachable Machine (TensorFlow.js, Download), place the files in a `model/` folder, and set `MODEL_URL = "./model/"` in the script.

## 7. Evaluation

Accuracy was measured with the in-app test panel: hold a gesture, select the true digit, press Record.

**Test conditions:** _(describe: number of trials per digit, lighting, background, distance, camera)_

| Digit | ML correct / trials | Classical correct / trials |
|---|---|---|
| 0 | _/_ | _/_ |
| 1 | _/_ | _/_ |
| 2 | _/_ | _/_ |
| 3 | _/_ | _/_ |
| 4 | _/_ | _/_ |
| 5 | _/_ | _/_ |
| **Overall** | _% | _% |

**Lighting comparison:** _(for example daylight vs tube light, one row per condition)_

**Observations:** _(which digits were confused, which mode was more robust, and why)_


## 8. Limitations

- Skin colour thresholding is sensitive to lighting, skin tone, shadows and skin-coloured backgrounds.
- Faces and other skin-coloured objects inside the green box are detected as the hand.
- Classical mode recognises only 0-5; operators use on-screen buttons.
- 0 vs 1 in classical mode relies on a bounding-box heuristic and is the least reliable case.
- Fingers held tightly together produce no convexity defect and may be miscounted.
- ML mode depends on the quality and variety of the training images.

## 9. Future work

- Adaptive or calibrated skin thresholds, and background subtraction.
- Training the classifier on segmented hand masks, so the image processing feeds the model.
- Gesture-based operators in classical mode, and support for larger numbers.

## 11. Credits

- OpenCV.js, TensorFlow.js and Google Teachable Machine.
- The gesture dataset and the Teachable Machine model were created by the author.
