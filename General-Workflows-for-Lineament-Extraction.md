Welcome to the Lineaments_python wiki!
#### Flowchart 1 — Common Semi-Automated Workflow (PCI Geomatica / Remote Sensing)
```mermaid
flowchart TD
    A[Input Data] --> B{Pre-Processing}
    B --> C1(PCA)
    B --> C2(Direction Filtering)
    B --> C3(Edge Detection / Sobel)
    C1 --> D(Lineament Extraction - PCI LINE / LINDA)
    C2 --> D
    C3 --> D
    D --> E(Post-Processing)
    E --> F1(Gap Filling / Linking)
    E --> F2(Rose Diagram)
    E --> F3(Coincidence Raster / Length Density)
    F1 --> G{Validation}
    F2 --> G
    F3 --> G
    G --> H[Field Checks / Geological Map Comparison]
```

#### Flowchart 2 — Python-Based Workflow (Open Source or Custom)
```mermaid
flowchart TD
    A[Input Data: DEM, Multispectral, Hyperspectral] --> B{Pre-Processing}
    B --> C1(PCA - sklearn)
    B --> C2(Directional Filtering - scipy/skimage)
    B --> C3(Edge Detection - skimage/OpenCV)
    C1 --> D1(Lineament Extraction - Tensor Voting / Hough / CNN)
    C2 --> D1
    C3 --> D1
    D1 --> E{Post-Processing}
    E --> F1(Skeletonization - skimage)
    E --> F2(Gap Filling - shapely/networkx)
    E --> F3(Strike/Dip Estimation - custom)
    F1 --> G[Rose Diagrams - matplotlib / pyrose]
    F2 --> G
    F3 --> G
    G --> H[Validation: Field Data / Statistical Metrics]

```

#### Flowchart 3 — Deep Learning Workflow (U-Net / CNN)
```mermaid
flowchart TD
    A[Input Data: UAV/Satellite Imagery] --> B{Pre-Processing}
    B --> C1(Resampling / Normalization)
    B --> C2(Data Augmentation)
    C1 --> D(CNN / U-Net Training - TensorFlow/PyTorch)
    C2 --> D
    D --> E(Post-Processing)
    E --> F1(Skeletonization - skimage)
    E --> F2(Length & Area Metrics - networkx)
    F1 --> G(Accuracy Assessment - Confusion Matrix, F1-score)
    F2 --> G
    G --> H[Validation: Field Checks / Independent Maps]

```