# Pill Detection and Classification

A computer vision pipeline that detects pills in a photograph and classifies each one as a scored tablet (cross mark) or a plain tablet, using only classical image processing.

## Overview

Given a single photograph of pills on a surface, the system detects every circular pill and classifies it based on whether it has a cross engraved on it. The classification uses shadow pattern analysis inside each detected pill region.

No machine learning or training data is required. All detection and classification runs with OpenCV on CPU.

## Method

### Detection

1. Convert the image to grayscale and apply a median blur to reduce surface texture noise
2. Binarize using a global threshold to isolate bright pill regions from the background
3. Apply the Hough Circle Transform to find circular objects within the expected radius range (80 to 137 px in the source image)
4. Filter each candidate circle by checking that at least 75% of the pixels inside it are bright, discarding shadows and background artifacts that happen to be circular

### Classification

For each accepted pill:
1. Extract the inner 60% of the circle as a region of interest
2. Apply Gaussian blur and adaptive Gaussian thresholding to detect subtle shadow patterns (the groove of the cross)
3. Calculate the shadow density inside the region
4. Pills with shadow density above the threshold are labeled as "with cross" (shown in red); the rest are "smooth" (shown in green)

### Output

The annotated image shows each detected pill with a colored border and center dot:
- Red: pill with cross mark
- Green: smooth pill

## Results

Tested on a 2560 x 1920 px photograph:

| Category | Count |
|----------|-------|
| Total detected | 53 |
| With cross mark | 24 |
| Smooth | 29 |

## Key Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `DIST_MINIMA` | 100 px | Minimum center-to-center distance to treat two circles as separate pills |
| `RADIO_MIN` / `RADIO_MAX` | 80 / 137 px | Radius range passed to Hough Circle Transform |
| `SOLIDEZ_MINIMA` | 0.75 | Minimum fraction of white pixels inside a circle to accept it as a pill |
| `UMBRAL_BLANCO` | 87 | Global threshold for white pill detection |
| `SENS_SOMBRA` | 0.008 | Shadow density threshold for cross/plain classification |
| `BLOCK_SIZE` / `VAL_C` | 43 / 7 | Adaptive threshold parameters for shadow detection |

These values are calibrated for the specific source image and may need adjustment for different photos.

## How to Run

The notebook is designed for Google Colab and uses `files.upload()` for the input image.

1. Open `M3_A2_deteccion_pastillas.ipynb` in Google Colab
2. Run all cells in order
3. Upload your pill image when prompted
4. The notebook prints pill counts and saves the annotated result as `resultado_deteccion.png`

**Dependencies** (all pre-installed in Colab):
- OpenCV (`opencv-python-headless`)
- NumPy
- Matplotlib

## Files

```
.
+-- M3_A2_deteccion_pastillas.ipynb    # Detection and classification notebook
+-- docs/
    +-- M3_A2_Objects_Report.pdf       # Full written report
```

## Future Work

**Non-circular shapes**: The Hough Circle Transform only detects circular pills. Extending detection to oval or oblong tablet shapes using contour analysis would make the system applicable to a broader range of pharmaceutical products.

**Color-based classification**: Add an HSV histogram step to classify pills by color in addition to shape, enabling a multi-class count breakdown useful for quality control.

**Lighting robustness**: The shadow-based cross detector depends on consistent, diffuse lighting. Testing with images taken under different angles and light sources would reveal where the classifier breaks down and motivate a more robust feature.

**Real-time detection**: Adapting the pipeline to process video frames would enable live pill counting on a conveyor belt or in a pharmacy dispensing system.

**Automatic parameter calibration**: Replace the fixed parameter set with a calibration step that estimates pill radius and shadow threshold from a small marked region of interest, reducing manual tuning when the image conditions change.
