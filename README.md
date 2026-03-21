# AI Flight Trajectory Prediction HUD
An LSTM-based trajectory forecasting system for UAVs, implemented with a hybrid safety approach.

## 🚀 Project Overview
This project uses Deep Learning to predict a plane's flight path 1.5 seconds into the future. It is designed to run on a **Raspberry Pi 4B**, providing real-time "Red Dot" trajectory markers on a Head-Up Display (HUD).

## 🧠 Model Architecture
- **Type:** LSTM (Long Short-Term Memory) Recursive Regression.
- **Input:** 2.0s lookback window (Pitch, Roll, Yaw, Alt, Speed, COG).
- **Output:** 3 Future "Red Dots" (0.5s, 1.0s, 1.5s forecast).
- **Accuracy:** 79% on validation sets.

## 🛠️ Tech Stack
- **Training:** TensorFlow/Keras, Google Colab.
- **Inference:** TensorFlow Lite (optimized for Edge AI).
- **Data:** Pixhawk/MAVLink flight logs (Normalized from mm to meters).

## 📊 Results
The model successfully predicts altitude trends and orientation shifts. Below is a 3D projection of a predicted path vs. the actual ground truth.

![Trajectory Plot](./images/trajectory_plot.png)

## 🛡️ Safety Guardrails
The system includes a "Hybrid" logic: If the LSTM predicts a trajectory exceeding safe pitch/roll limits (e.g., > 60°), a hardcoded safety override triggers a "PULL UP" warning on the HUD.
