# Satellite_Image_Segmentation_project
# 🛰️ Satellite Image Segmentation using Deep Learning

This project implements an **end-to-end Geospatial AI pipeline** for satellite image segmentation using **PyTorch**, **Rasterio**, and **GeoPandas**.

## 🚀 Features
- Deep learning–based segmentation using U-Net
- GPU-based inference (Google Colab / local)
- GeoTIFF handling with spatial metadata
- Raster → Vector conversion (GeoJSON / Shapefile)
- GIS-ready outputs compatible with QGIS / ArcGIS Pro

## 🧠 Tech Stack
- Python, PyTorch
- Rasterio, GeoPandas, Shapely
- Matplotlib
- Google Colab (GPU)

## 📂 Project Workflow
1. Load satellite GeoTIFF image  
2. Run segmentation using trained U-Net  
3. Save prediction as GeoTIFF mask  
4. Convert mask to vector polygons  
5. Clean and export GIS-ready GeoJSON  



```bash
pip install -r requirements.txt
