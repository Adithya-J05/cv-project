# 💪 Bicep Curl Counter using MediaPipe

## 📌 Project Overview

This project is an AI-based fitness application that detects and counts
**bicep curls in real-time** using computer vision. It uses the
**MediaPipe Pose** library to track body landmarks and calculate joint
angles.

------------------------------------------------------------------------

## ⚙️ How It Works

1.  **Pose Detection**
    -   Uses MediaPipe to detect full-body landmarks.
    -   Extracts coordinates of:
        -   Shoulder
        -   Elbow
        -   Wrist
2.  **Angle Calculation**
    -   The `calculateAngle` function computes the angle at the elbow
        using trigonometry.
3.  **State Tracking**
    -   **Down Position** → Arm extended (angle \> 160°)
    -   **Up Position** → Arm contracted (angle \< 40°)
4.  **Rep Counting Logic**
    -   A rep is counted when:
        -   Arm goes from **down → up → down**

------------------------------------------------------------------------

## 🧠 Key Features

-   Real-time pose detection
-   Accurate elbow angle calculation
-   Automatic rep counting
-   Visual feedback with angle display
-   Lightweight and fast (no deep learning model required)

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   Python
-   OpenCV
-   MediaPipe
-   NumPy

------------------------------------------------------------------------

## ▶️ How to Run

1.  Install dependencies:

``` bash
pip install opencv-python mediapipe numpy
```

2.  Run the notebook:

``` bash
jupyter notebook bicep_curl_counter.ipynb
```

3.  Press **'q'** to exit the webcam window.

------------------------------------------------------------------------

## 📈 Future Improvements

-   Track both arms simultaneously
-   Add voice/audio feedback
-   Improve form correction (shoulder stability)
-   Add GUI/dashboard for workout stats

------------------------------------------------------------------------

## 📷 Output

-   Displays:
    -   Elbow angle
    -   Total repetitions
    -   Real-time skeleton tracking

------------------------------------------------------------------------

## 👨‍💻 Author

Adithya J

------------------------------------------------------------------------

## 🚀 Notes

-   Ensure good lighting for better accuracy
-   Keep the full arm visible in the camera frame
