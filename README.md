# Image Processing Playground

An interactive web application built with Streamlit and OpenCV that lets you upload an image and apply a wide range of classical computer vision techniques in real time — no code required.

---

## Features

Every technique is exposed through interactive sliders, dropdowns, and checkboxes. Results are displayed side by side with the original image so changes are immediately visible.

| Category | Methods Available |
|---|---|
| **Thresholding** | Simple, Adaptive (Mean/Gaussian), Otsu's |
| **Blurring & Smoothing** | Averaging, Gaussian, Median, Custom 2D Convolution |
| **Edge Detection** | Sobel, Laplacian, Canny |
| **Contour Detection** | Binary threshold → contour overlay |
| **Template Matching** | TM_CCOEFF, TM_CCOEFF_NORMED, TM_CCORR, TM_CCORR_NORMED, TM_SQDIFF, TM_SQDIFF_NORMED |
| **Watershed Segmentation** | Otsu + distance transform + marker-based watershed |
| **Color Space Conversion** | Grayscale, RGB, HSV |
| **Image Operations** | Resize, Crop, Rectangular Mask, Brightness/Contrast |

---

## Getting Started

### Install dependencies

```bash
pip install streamlit opencv-python numpy matplotlib pillow
```

### Run the app

```bash
streamlit run app.py
```

The app opens in your browser at `http://localhost:8501`.

---

## Usage

1. **Upload an image** — PNG, JPG, or JPEG accepted.
2. **Select a technique** from the dropdown.
3. **Adjust parameters** using the sliders and controls that appear.
4. **View the result** — original and processed images are shown side by side.
5. **Save** — click "Save Processed Image" to write the result to `processed_image.jpg` in the working directory.

---

## Techniques — Details

### Thresholding

Converts the image to grayscale, then applies one of three thresholding strategies:

- **Simple Thresholding** — fixed threshold value with selectable mode: `BINARY`, `BINARY_INV`, `TRUNC`, `TOZERO`, `TOZERO_INV`.
- **Adaptive Thresholding** — threshold computed locally per pixel using a block neighborhood. Block size and constant `C` are adjustable. Supports Mean and Gaussian adaptive methods.
- **Otsu's Thresholding** — automatically finds the optimal global threshold by minimizing intra-class variance. Optional Gaussian pre-blur available.

### Blurring & Smoothing

- **Averaging** — uniform box filter over an N×N kernel.
- **Gaussian** — weighted blur with adjustable kernel size and sigma.
- **Median** — replaces each pixel with the median of its neighborhood; effective for salt-and-pepper noise.
- **Custom 2D Convolution** — uniform normalized kernel applied via `cv2.filter2D`, equivalent to averaging but illustrates the convolution interface.

### Edge Detection

- **Sobel** — computes horizontal and vertical gradients separately, combines them as `√(Gx² + Gy²)`. Kernel size adjustable (use `-1` for Scharr operator).
- **Laplacian** — second-order derivative edge detector. No parameters.
- **Canny** — two-threshold hysteresis edge detector. Lower and upper thresholds are fully adjustable.

### Contour Detection

Binarizes the image with a user-defined threshold, then calls `cv2.findContours` with `RETR_TREE` and `CHAIN_APPROX_SIMPLE`. All detected contours are drawn in green over the original image. The count of detected contours is shown in the title.

### Template Matching

Upload a second (template) image. The app computes the match response map between the uploaded image and the template using the selected method, finds the best match location, and draws a bounding rectangle. The correct peak detection (min vs. max) is handled automatically based on the method: `TM_SQDIFF`/`TM_SQDIFF_NORMED` use the minimum; all others use the maximum.

### Watershed Segmentation

A full marker-based watershed pipeline:

1. Otsu threshold on grayscale
2. Morphological opening to remove noise
3. Sure background via dilation
4. Sure foreground via distance transform (adjustable threshold)
5. Unknown region = sure_bg − sure_fg
6. Connected component markers → `cv2.watershed`
7. Segment boundaries drawn in red

### Color Space Conversion

Converts the BGR input to Grayscale, RGB, or HSV and displays the result.

### Image Operations

- **Resize** — scales both axes by a uniform factor (0.1× to 2.0×).
- **Crop** — interactive region selection via Y1/Y2/X1/X2 sliders.
- **Mask** — rectangular mask centered at a user-defined point; reveals only the masked region.
- **Brightness / Contrast** — applies `cv2.convertScaleAbs(img, alpha=contrast, beta=brightness)`.

---

## Requirements

```
streamlit
opencv-python
numpy
matplotlib
pillow
```

Python 3.8+ recommended.

---

## Notes

The "Save Processed Image" button writes to `processed_image.jpg` in the current working directory. If you run this on a hosted Streamlit instance (e.g. Streamlit Cloud), the saved file will not be accessible from your local machine — consider replacing it with a `st.download_button` for download-in-browser support:

```python
_, buf = cv2.imencode(".jpg", output_bgr)
st.download_button("Download Processed Image", buf.tobytes(), "processed_image.jpg", "image/jpeg")
```
