# 🍎 Apple Sensor Fusion (Orientation Estimation)

## 🧠 Overview

This project demonstrates a basic sensor fusion technique used in robotics. It combines data from two sensors — **IMU** and **Vision** — to improve the accuracy of orientation estimation.

This concept is widely used in Apple devices for motion tracking and augmented reality applications.

---

## 🎯 Objective

To compute the fused orientation angle using the formula:

Fused Angle = (IMU + Vision) / 2

---

## 📊 Dataset Used

* EuRoC MAV Dataset
  🔗 https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets

Used for visual-inertial sensor fusion research.

---

## ⚙️ Implementation

* Language: Python
* Platform: Google Colab / VS Code
* Concept: Sensor Fusion (Mean Method)

---

## 🧮 Example

* IMU = 32°
* Vision = 28°

**Output:**
Fused Angle = 30°

---

## 🏭 Industry Application

Used in:

* iOS motion tracking
* Augmented Reality (ARKit)
* Autonomous systems

---

## ▶️ How to Run

1. Open in Google Colab or VS Code
2. Run the Python script
3. Input IMU and Vision values
4. Get the fused angle

---

## 📌 Output

IMU: 32°
Vision: 28°
Fused Angle: 30°

---

## ✅ Result

The fused orientation angle is successfully calculated as **30°** by combining IMU and Vision data.
