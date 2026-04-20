# Digital-image-processing

## Project Overview

Digital image processing projects implemented in Jupyter Notebook. The work covers frequency domain filtering, image deblurring, guided filtering, coin detection and classification, connected component labeling, and Canny edge detection.
## Description

Collection of digital image processing exercises demonstrating fundamental concepts in frequency domain analysis, image restoration, segmentation, and edge detection. Projects include theoretical derivation of 2D Gaussian DFT properties, frequency vs spatial domain filtering, motion deblurring with Wiener filter accounting for gamma correction, self-guided and fast self-guided filters for edge-preserving smoothing, robust coin segmentation using Canny edge detection and Hough circle transform, connected component labeling using BFS algorithm, coin classification based on surface area, and complete Canny edge detector implementation from scratch with all processing steps.

## Project 1:

**Topics:**
- RGB to LCH color space conversion for bus recolorization
- HDR tone mapping using logarithmic, power-law, and piecewise transformations
- YUV-based sharpening with Laplacian mask and noise control
- Custom CLAHE implementation with histogram clipping, adaptive local processing, and bilinear interpolation

**Key Concepts Covered:**

- Binary image segmentation and morphological operations
- Connected component analysis and region properties
- Gradient-based edge detection
- Image filtering and noise reduction
- Histogram processing and equalization
- Adaptive local processing techniques

## Project 2:

**Topics:**
- Analytical derivation of 2D discrete Fourier transform of anisotropic Gaussian function and relationship between spatial and frequency domain standard deviations
- Frequency domain Gaussian filtering with Ipfilter, spatial domain equivalent filtering, and error analysis for square and rectangular images
- Image deblurring using Wiener filter with sRGB gamma correction (γ=2.2) and motion kernel from gyroscope data
- Self-guided filter implementation with local mean and variance calculations for edge-preserving smoothing
- Fast self-guided filter using decimated domain processing for computational efficiency
- Performance benchmarking and PSNR analysis between standard and fast implementations

**Key Concepts Covered:**

- 2D discrete Fourier transform properties and Gaussian function
- Frequency domain filtering and filter mask design
- Relationship between spatial and frequency domain parameters: σ_F = N/(2πσ_S)
- Anisotropic filtering with different sigma values per dimension
- Wiener deconvolution for motion blur restoration
- Gamma correction handling in image processing pipelines
- Guided filtering theory with local statistics
- Box filter correlation for mean and variance computation
- Image decimation and zoom for accelerated processing
- Peak Signal-to-Noise Ratio (PSNR) for quality assessment

## Project 3:

**Topics:**
- Coin detection using Canny edge detection with interactive parameter tuning and Hough circle transform for circle detection
- Binary mask generation for coin segmentation using edge detection and morphological operations
- Connected component labeling using breadth-first search (BFS) algorithm with 8-connectivity
- Coin classification into 1 dinar and 5 dinar categories based on segmented region areas
- Performance evaluation with accuracy tables showing detection results across 9 test images
- Full Canny edge detector implementation including Gaussian filtering, Sobel gradient computation, gradient magnitude and angle calculation, non-maximum suppression with 4-direction quantization (0°, 45°, 90°, -45°), double thresholding with hysteresis edge tracking

**Key Concepts Covered:**

- Canny edge detection with parameter optimization
- Hough circle transform for circular object detection
- Morphological operations for hole filling
- Connected component labeling (8-connectivity)
- Breadth-first search (BFS) for region labeling
- Region area calculation and threshold-based classification
- Gaussian filtering and kernel size determination (6σ rule)
- Sobel operator for gradient computation
- Gradient quantization to 4 directions
- Non-maximum suppression
- Double thresholding (high/low thresholds)
- Hysteresis edge tracking for connecting weak edges



## Tools & Technologies

- **Language:** Python
- **Environment:** Jupyter Notebook
- **Libraries:** scikit-image, scipy, numpy, matplotlib
