# Abbas Najmi

**Earth Observation Engineer | Satellite image processing, edge AI and mission integration**

## About me

I build Earth Observation processing pipelines and deploy geospatial AI on constrained hardware. My work connects satellite imagery, scientific processing and software engineering, from EO data preparation to mission integration and operational applications.

At **Little Place Labs**, I designed and built **Orbitfy PrepStream**, the Orbitfy Suite's onboard preprocessing engine, and led technical integrations for missions including **Loft Orbital YAM-6** and **TakeMe2Space OrbitLab**. My experience includes multispectral, hyperspectral and SAR processing, containerised deployment, and adapting software to different onboard compute environments.

I currently lead Earth Observation and hydrology work at **Rajmi Geoexplorations & Engineering**, combining remote sensing with terrain analysis, flood studies and infrastructure applications. This includes leading development of SAR/InSAR deformation-monitoring capabilities. My earlier civil and geotechnical engineering background helps me connect geospatial outputs to practical engineering questions.

## Selected projects

I built these with AI assistance. Each one is tested on **real data**, runs automated tests on GitHub, and says what it does not cover.

| Project | What it does | Result on real data |
| --- | --- | --- |
| [EO Data Pipeline](https://github.com/Abbas47/eo-data-pipeline) | Sentinel-2 bands to cloud-masked NDVI as COG and Zarr | A full tile over Indore in 0.18 GB of memory, against 3.2 GB when loaded whole |
| [Edge EO Benchmark](https://github.com/Abbas47/edge-eo-benchmark) | Accuracy, speed and memory of ONNX models on CPU, CUDA and TensorRT | On an RTX 2060 with TensorRT, FP16 doubled batch throughput with no accuracy loss; standard INT8 files failed silently |
| [Flood & Terrain Lab](https://github.com/Abbas47/flood-terrain-lab) | Catchments from elevation models and runoff from storms | Logan River basin: 558.5 km², against 554.3 km² from the USGS |
| [InSAR Time-Series Lab](https://github.com/Abbas47/insar-timeseries-lab) | Velocity, seasonality and uncertainty from displacement products | Ancona landslide: median difference of 0.03 mm/year from the published velocities |
| [Deforestation in Brazil](https://github.com/Abbas47/Deforestation-Analysis-Brazil) | Forest loss and new cropland in six biomes, comparing Global Forest Watch and MapBiomas at 30 m on Google Earth Engine | MapBiomas clearing within 0.001% of the official national figures for every year from 2010 to 2023 |
| [Forest Height from Space](https://github.com/Abbas47/forest-height-ml) | Forest height from Sentinel-1 and Sentinel-2, learned from 58,000 GEDI laser footprints and tested on 38,000 in a region the model never saw | Typical error of 4.8 m in unseen parts of central India and 7.8 m in the Western Ghats |
| [Geo Web App](https://github.com/Abbas47/geoweb-app) | Answers spatial questions about Indore, typed in plain English, on a map | 49 hospitals within 2 km of Rajwada, the same as a separate calculation |
| [Geospatial Functions](https://github.com/Abbas47/geospatial-functions) | Scripts to download, check, convert, tile, label and measure satellite images | Downloads only the area you need: 13 MB instead of 481 MB for 10 x 10 km |

## Technical experience

- **EO and geospatial data:** Python, GDAL, Rasterio, GeoPandas, Dask, Zarr, PyProj, PostGIS, QGIS and Google Earth Engine.
- **Machine learning:** PyTorch, TensorFlow, scikit-learn, ONNX and OpenCV; semantic segmentation, object detection and multimodal imagery fusion.
- **Edge deployment:** NVIDIA Jetson AGX Orin / Orin NX, CUDA, TensorRT, Docker, Podman and Linux; deployment experience with AMD Versal AI Edge and Xilinx Zynq UltraScale+ platforms.
- **Engineering and applications:** pytest, CI/CD, geospatial APIs, mission integration, DEM analysis, catchment delineation and HEC-RAS 2D workflows.

## Research and education

**MSc in Geoinformation Science and Earth Observation**, Faculty ITC, University of Twente, with a background in Civil Engineering.

First author of *Integrating Remote Sensing and Street View Imagery for Mapping Slums* (ISPRS International Journal of Geo-Information, 2022), combining satellite and street-level imagery through deep learning.

[Read the publication](https://doi.org/10.3390/ijgi11120631) · [Explore the code](https://github.com/Abbas47/slum-mapping-street-view)

## Connect

[LinkedIn](https://www.linkedin.com/in/abbasnajmi/) · [Email](mailto:najmiabbas09@gmail.com)
