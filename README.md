# ✋ Hand Gesture Recognition System

Real-time hand gesture recognition using classical computer vision and machine learning (SVM, Decision Trees, Fuzzy Logic). Detects finger count, motion direction, hand orientation, and classifies gestures from webcam feed.

---

## 🚀 Features

- **Finger Detection** – Counts extended fingers via contour area & convexity filtering.
- **Hand Motion Tracking** – Computes direction (left/right/up/down) using Farneback optical flow.
- **Gesture Classification** – Uses SVM + Decision Tree (combined) or fuzzy inference.
- **Hand Orientation** – Identifies palm orientation (left, right, palm, back).
- **Real‑time GUI** – Tkinter interface with live video and on‑screen results.
- **Modular Design** – Easily extend with CNN (TensorFlow/PyTorch).

---

## 🧠 How It Works

1. **Capture** – Webcam frame → grayscale → thresholding → binary image.
2. **Contour Analysis** – Finds hand contour, filters small/large blobs to isolate fingers.
3. **Optical Flow** – Farneback method computes pixel motion between consecutive frames.
4. **Feature Extraction** – Hu moments, convexity defects, or geometric features.
5. **Classification** – SVM and Decision Tree trained on extracted features; fuzzy rules for rule‑based recognition.
6. **GUI Display** – OpenCV window + Tkinter overlay showing results.

---

## 🛠️ Tech Stack

| Category       | Tools/Libraries                                          |
|----------------|----------------------------------------------------------|
| Language       | Python 3.x                                               |
| Image Processing| OpenCV, NumPy                                           |
| Machine Learning| scikit‑learn (SVM, DecisionTreeClassifier)              |
| Fuzzy Logic    | Custom rules (can be extended with `scikit-fuzzy`)       |
| GUI            | Tkinter (built‑in), OpenCV highgui                      |
| (Optional) DL  | TensorFlow / PyTorch for CNN‑based recognition           |

---

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/Altafhosyeen/hand-gesture-recognition.git
cd hand-gesture-recognition

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate         # Windows

# Install dependencies
pip install opencv-python numpy scikit-learn

# Optional: for fuzzy logic
pip install scikit-fuzzy

# Optional: for CNN
pip install tensorflow