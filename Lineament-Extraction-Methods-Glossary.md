### Algorithms & Methods Glossary

| Algorithm / Method | Brief Explanation |Wiki Link|
|--------------------|-------------------|---------|
| **Hough Transform** | Identifies straight or curved lines by transforming points in image space into a parameter space where features become peaks. Resistant to noise and gaps. |[Wiki](https://en.wikipedia.org/wiki/Hough_transform)|
| **Edge Following as Graph Searching (EFGS)** | Traces connected edge pixels to form continuous lines before applying further analysis (often used before Hough Transform). |???|
| **Line Segment Tracking Algorithm (STA)** | Follows pixel brightness and continuity across multiple directions to extract connected line segments automatically. |???|
| **Tensor Voting** | Infers salient features like curves and junctions by propagating orientation information through a voting field, useful for detecting perceptual lineaments. |????|
| **PCI Geomatica LINE module** | Proprietary tool using edge detection, curve fitting, and segment linking to extract lineaments. Parameters control sensitivity and linking criteria. |????|
| **Spectral Analysis (FFT)** | Converts spatial data into frequency space to analyze patterns like orientation and periodicity of features (e.g., lineament density). |????|
| **LINDA (LINeament Detection and Analysis)** | Automated tool integrating STA, line grouping, Bézier smoothing, and fault geometry estimation (strike, dip, and type). |[Wiki]()|
| **PCA (Principal Component Analysis)** | Reduces data dimensionality and enhances important features by combining image bands into uncorrelated principal components. |[Wiki]()|
| **Directional Filtering** | Applies filters that highlight features in specific orientations, improving edge detection for linear features. |[Wiki]()|
| **Sobel Filtering** | A gradient-based edge detection technique emphasizing areas with high spatial intensity change. |[Wiki]()|
| **GLCM (Grey Level Co-occurrence Matrix)** | Texture analysis method computing second-order statistics (e.g., contrast, entropy) from image grayscale values to characterize patterns such as lineaments. |[Wiki]()|
| **CNN (Convolutional Neural Network)** | A deep learning method that automatically detects spatial patterns/features through multiple convolutional layers, used here for fault/lineament detection. |[Wiki]()|
| **U-Net** | A CNN architecture specifically designed for image segmentation tasks. Effective for detecting continuous features like lineaments in complex imagery. |[Wiki]()|
| **Topographic Position Index (TPI)** | A morphometric measure that identifies landform positions relative to surrounding terrain, useful for lineament extraction. |[Wiki]()|
| **Multidirectional Hillshade** | Combines hillshade images from multiple illumination azimuths to highlight linear features in all orientations. |
| **GLCM Texture Metrics** | Includes measures like contrast, correlation, and entropy that describe image texture for feature extraction, especially structural features in remote sensing. |[Wiki]()|
| **Adaptive Tilt Multi-Directional Shading (ATMDS)** | Enhances terrain features using variable illumination from multiple directions, improves morphotectonic feature detection. |[Wiki]()|
| **Segment Tracing Algorithm (STA)** | Detects line segments by tracing the most continuous and longest edges in an image, foundational to automated lineament detection. |[Wiki]()|

### Pre- & Post-Processing Methods Glossary

| Method | Description |
|--------|-------------|
| **PCA (Principal Component Analysis)** | Reduces data dimensionality and highlights key spectral features, often improving the contrast of structural elements for lineament extraction. |
| **Crosta PCA** | Specialized PCA applied to multispectral or hyperspectral data to enhance alteration minerals or lithological variations, widely used in geological mapping. |
| **Directional Filtering** | Applies filters emphasizing features in specific orientations, aiding in the detection of linear structures aligned along geologic trends. |
| **Edge Detection (Sobel, Canny, etc.)** | Highlights zones of rapid intensity change; commonly a first step before lineament extraction. |
| **Median Filtering** | Reduces random noise while preserving edges, improving the clarity of linear features. |
| **Gaussian High-Pass Filtering** | Enhances small or subtle features by removing low-frequency background information. |
| **Tensor Voting** | Propagates orientation and saliency information to reinforce coherent linear structures while suppressing noise. |
| **Adaptive Tilt Multi-Directional Shading (ATMDS)** | Enhances DEM features with variable illumination from multiple directions to emphasize morphotectonic elements. |
| **Multidirectional Hillshade** | Generates hillshade images from several azimuths to uniformly highlight linear features regardless of their orientation. |
| **Pan-sharpening** | Merges high-resolution panchromatic data with lower-resolution multispectral data to create a high-resolution color image. |
| **Speckle Filtering** | Removes radar speckle noise, especially in SAR datasets, to enhance feature detection. |
| **Radiometric/Atmospheric Correction** | Adjusts imagery to account for sensor inconsistencies and atmospheric effects, improving comparability across scenes. |
| **Detrending** | Removes large-scale topographic trends to focus on local features relevant to lineament analysis (used in FFT workflows). |
| **Slope Filtering** | Suppresses minor slope variations that might obscure or distort linear features during spectral or spatial analysis. |
| **Gap Filling & Segment Linking** | Connects discontinuous line segments into coherent lineaments (controlled in PCI LINE with ATHR and DTHR parameters). |
| **Bézier Smoothing** | Applies a mathematical curve to smooth digitized lineaments or contacts while maintaining overall geometry. |
| **Coincidence Raster Creation** | Combines multiple lineament extraction results into a single consensus map to reduce false positives and improve reliability. |
| **GLCM (Grey Level Co-occurrence Matrix) Texture Analysis** | Calculates texture metrics like contrast, correlation, and entropy from grayscale images to identify structural patterns. |
| **Spectral Analysis (FFT)** | Converts spatial data into frequency space to analyze feature periodicity, orientation, and density. |
| **Data Augmentation** | Creates additional training data by altering original images (e.g., rotations, scaling), improving CNN generalization. |
| **Skeletonization** | Reduces features to their minimal centerlines while retaining topology, often used post-CNN or edge detection. |
| **Medial Axis Skeletonization** | A specific form of skeletonization that represents shapes by their symmetric axes, used for precise lineament length estimation. |
| **Profile Gap Filling** | Joins fragmented line segments based on spatial continuity or matching orientation, commonly applied after Hough Transform or STA. |
| **Strike/Dip/Fault Type Estimation** | Analytical step to interpret detected lineaments in terms of geologic orientation and kinematic style. |
| **Rose Diagram Analysis** | Visualizes the orientation distribution of lineaments, aiding in tectonic interpretation and validation. |
| **Schmidt Net Plotting** | Projects three-dimensional orientation data (strike/dip) onto a two-dimensional net for detailed structural analysis. |