# UAV-Based Traffic Congestion Detection

An end-to-end pipeline for detecting and grading road-traffic congestion from drone (UAV) video: vehicle detection, multi-object tracking, traffic-parameter extraction, and a congestion-level mapping module.

## Pipeline

| Stage | What it does |
|---|---|
| 1. Setup & configuration | Environment, paths and run settings |
| 2. Preprocessing | Converts VisDrone annotations to YOLO format |
| 3. Detection benchmarking | Compares **YOLOv8** and **RT-DETR** (Ultralytics) for vehicle detection |
| 4. UAVDT loading | Ground-truth parser plus frame/video utilities |
| 5. Multi-object tracking | **ByteTrack** model-based tracks, plus ground-truth tracks to check parameter extraction independently of detector/tracker noise |
| 6. Traffic parameter extraction | Density, occupancy and speed, with GSD-based calibration |
| 7. **Congestion-level mapping** | Core contribution: maps traffic parameters to congestion levels |
| 8. Manual validation | Scaffolding for manual labels and a confusion matrix |
| 9. End-to-end demo | Full pipeline on one UAVDT sequence |

## Datasets

- **VisDrone**: drone imagery used to train and benchmark the vehicle detectors
- **UAVDT**: UAV video sequences used for tracking and congestion analysis

The datasets are not included in this repository. Download them from their official sources and attach them as inputs (the notebook was developed on Kaggle).

## Tech stack

Python · PyTorch · Ultralytics (YOLOv8, RT-DETR) · ByteTrack · OpenCV · NumPy · Pandas · Matplotlib

## How to run

1. Open `uav_traffic_congestion_pipeline.ipynb` on Kaggle or Colab with a GPU (developed on 2x NVIDIA T4).
2. Attach the VisDrone and UAVDT datasets and update the paths in the configuration cell.
3. Run the cells in order. The full run takes about 5 hours on 2x T4.

## Author

**Muhammad Tasib Ahasan**, CS graduate, BRAC University  
[LinkedIn](https://www.linkedin.com/in/muhammad-tasib-ahasan-0b1b1121b) · [Kaggle](https://www.kaggle.com/muhammadtasibahasan)
