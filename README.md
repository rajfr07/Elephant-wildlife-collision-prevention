# Elephant Intrusion Detection System for Railway Corridors

An AI-based computer vision system for detecting and tracking wildlife in railway corridors and analysing animal movement to identify potential railway intrusion risks.

## Overview

Wildlife–train collisions are a serious concern for railway safety and animal conservation, particularly in regions where railway tracks pass through forest habitats.

This project implements a computer vision-based animal monitoring pipeline using YOLOv11 and ByteTrack. It detects animals in video footage, tracks their movement across consecutive frames, predicts short-term movement, and evaluates potential intrusion risks using predefined danger zones.

The system focuses on elephant detection while also supporting multiple animal classes.

## Objectives

- Detect elephants and other animals in railway monitoring footage.
- Track detected animals across consecutive video frames.
- Extract movement information from tracked animal positions.
- Predict short-term animal movement using historical observations.
- Identify potential railway intrusion risks using predefined danger zones.
- Generate annotated videos and structured CSV outputs for analysis.

## System Architecture

The pipeline consists of the following stages:

1. **Animal Detection:** YOLOv11n identifies animals in video frames.
2. **Object Tracking:** ByteTrack associates detections across frames and maintains object identities.
3. **Movement Analysis:** Historical tracking positions are used to extract animal movement observations.
4. **Trajectory Prediction:** Linear extrapolation estimates short-term future positions.
5. **Risk Assessment:** Predicted movement is evaluated against predefined danger-zone polygons.
6. **Output Generation:** Annotated videos and CSV files are generated for further analysis.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Object Detection | YOLOv11n |
| Deep Learning Framework | PyTorch |
| Detection Framework | Ultralytics |
| Object Tracking | ByteTrack |
| Video Processing | OpenCV |
| Numerical Processing | NumPy |
| Data Analysis | Pandas |
| Development Environment | Google Colab |
| Training Hardware | NVIDIA T4 GPU |

## Animal Detection Model

The project uses a YOLOv11n-based object detection model trained to recognise 12 animal categories.

**Detected classes:**

- Bear
- Buffalo
- Camel
- Cat
- Cow
- Deer
- Dog
- Donkey
- Elephant
- Leopard
- Lion
- Tiger

**Training configuration:**

| Parameter | Value |
|---|---|
| Model | YOLOv11n |
| Training Epochs | 50 |
| Image Size | 640 × 640 |
| Batch Size | 16 |
| Training Environment | Google Colab |
| GPU | NVIDIA T4 |

### Model Evaluation

The following are the overall detector validation metrics:

| Metric | Result |
|---|---:|
| Precision | 92.1% |
| Recall | 85.7% |
| mAP@50 | 92.6% |
| mAP@50–95 | 71.8% |

**Elephant-specific performance:**

| Metric | Result |
|---|---:|
| Precision | 88.6% |
| mAP@50 | 97.8% |

The F1-score calculated from the overall precision and recall is approximately 88.8%.

*Note: These metrics evaluate the object detection model, not the complete collision-risk assessment pipeline.*

## Object Tracking

ByteTrack is integrated to associate detected animals across consecutive video frames.

The tracking component helps:

- Maintain animal identities across frames.
- Record sequential animal positions.
- Extract movement observations.
- Provide historical position data for trajectory estimation.

## Movement Analysis and Trajectory Prediction

The system analyses the historical positions of tracked animals to estimate their movement.

A short-term linear extrapolation approach uses previous tracking observations to estimate future positions over a 30-frame prediction horizon.

This provides a basic estimate of the animal's movement direction and possible future location.

The prediction is based on image coordinates and should not be interpreted as calibrated real-world velocity.

## Intrusion Risk Assessment

A predefined polygon-based danger zone is used to represent a potentially hazardous railway area.

The predicted animal movement is evaluated against this region to identify potential intrusion risks.

The current implementation uses rule-based assessment rather than a trained collision-probability model.

## Outputs

The pipeline generates:

- Annotated animal detection videos.
- ByteTrack tracking demonstrations.
- Animal movement CSV files.
- Predicted movement outputs.
- Collision-risk assessment CSV files.

Example output categories include:

- `elephant_movement.csv`
- `deer_movement.csv`
- `final_multi_animal_movement.csv`
- `movement_predictions.csv`
- `elephant_collision_risk.csv`
- `deer_collision_risk.csv`

## Project Structure

A suggested repository structure:
Elephant-Intrusion-Detection/
│
├── notebooks/
│   ├── animal_detection.ipynb
│   ├── animal_tracking.ipynb
│   ├── movement_analysis.ipynb
│   └── risk_assessment.ipynb
│
├── outputs/
│   ├── videos/
│   └── csv/
│
├── screenshots/
│
├── README.md
└── requirements.txt
*The structure above is a recommended organisation; filenames can be adjusted to match the actual uploaded notebooks.*

## Limitations

- The movement prediction currently uses linear extrapolation.
- Predictions are based on image-coordinate observations rather than calibrated physical distances.
- The danger-zone assessment is rule-based.
- The system does not currently establish a validated probability of an actual train–animal collision.
- Performance may vary with video resolution, lighting, occlusion, and animal visibility.

## Future Improvements

- Integrate railway vehicle detection and tracking.
- Estimate train movement and speed.
- Develop joint animal–train trajectory prediction.
- Incorporate uncertainty-aware collision-risk estimation.
- Evaluate the system using real railway monitoring scenarios.
- Explore thermal and other sensor-based monitoring approaches.

## Research Direction

This project provides the animal detection and tracking foundation for further research into early-warning systems for wildlife protection near railway corridors.

The next stage focuses on combining animal movement with railway vehicle trajectories to assess potential collision risks.

Team Members:
1)Raj Ankit
2)Priyasha Priyadarshini 
