# Retinal Fundus Feature Detection

A comparison of classical computer vision techniques for detecting blood vessels, vessel branch points, and key regions in retinal fundus images. These features support the screening of eye conditions such as age-related macular degeneration (ARMD).

*ENGR 422 – Computer Vision, American University of Iraq, Sulaimani (AUIS), Spring 2026*

## Experiments

The notebook runs each stage on 15 curated fundus images from several public datasets:

1. **Preprocessing:** Compares standard grayscale, the green channel (the highest vessel contrast in fundus images) and the green channel enhanced with **CLAHE**.
2. **Edge detection:**
   - **Sobel vs. Canny**, with Canny tested at three threshold settings (sensitive 20/50, balanced 40/100, strict 80/200).
   - **Canny vs. Laplacian of Gaussian (LoG)**.
3. **Corner detection:** **Harris vs. Shi-Tomasi** for locating vessel bifurcations and crossings.
4. **Blob / keypoint detection:** **SIFT vs. ORB** across scale space, comparing accuracy and speed.

## Repository structure

```
├── retinal_fundus_experiments.ipynb   # All experiments and visualizations
└── submission_images/                 # The 15 fundus test images
```

## Run it

```bash
pip install opencv-python numpy matplotlib
jupyter notebook retinal_fundus_experiments.ipynb
```

The first cell also lets the notebook run on Google Colab by downloading the images automatically.

## Tools

Python · OpenCV · NumPy · Matplotlib
