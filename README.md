# Ivory Coast: Multispectral Crop Classification System

### 1. The "So What?" (Project Mandate)
Agricultural yield estimation in West Africa is hindered by a lack of ground-truth data. This project implements a **Remote Sensing Classifier** that leverages Sentinel-2 satellite imagery to automatically categorize crop types (Oil Palm, Rubber, Cocoa) without manual field surveying.

**Core Objective:** Enable low-latency supply chain monitoring for agricultural cooperatives by translating raw spectral data into actionable land-use maps.

### 2. Methodological Rigor
* **Spectral Feature Engineering:** The pipeline does not treat satellite images as standard RGB. It utilizes specific **Sentinel-2 Bands** (Visible + Near-Infrared) to capture chlorophyll content and vegetation health indices.
* **Geospatial Processing:** Analysis of GeoTIFF raster data to extract pixel-level intensity vectors.
* **Feasibility Check:**
    * *Current Status:* Feasibility Study (N=282 test samples).
    * *Scale Requirement:* Production deployment for the entire Côte d’Ivoire region requires migrating the feature extraction loop to **Google Earth Engine (GEE)** or a distributed **Dask** cluster to handle terabytes of raster data.

### 3. Key Metrics
* **Multi-Class Log Loss:** The primary optimization metric, penalizing confident but incorrect predictions (Target: < 0.5).
* **Class Balance:** Analysis of prediction distribution to prevent mode collapse (e.g., predicting "Rubber" for every pixel).

### 4. Tech Stack
* **Geospatial:** Rasterio (GeoTIFF processing).
* **Core:** Python 3.9+, Numpy, Pandas.
* **ML:** Scikit-Learn (Random Forest / Gradient Boosting).

### 5. Quick Start
1.  **Install Dependencies:**
    ```bash
    pip install pandas numpy scikit-learn rasterio matplotlib
    ```
2.  **Data Setup:**
    Place the `*.tif` satellite images in the `data/images/` directory.
3.  **Run Extraction:**
    Execute the notebook to parse spectral bands and train the classifier.

### 6. Repository Structure