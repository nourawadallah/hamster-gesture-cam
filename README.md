# Hamster Gesture Cam

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Gesture%20Detection-orange)

Real-time gesture detection that triggers hamster reaction images using your webcam XD

<p align="center">
  <img src="pics/two.jpg" width="400">
  <img src="pics/tongue.jpg" width="400">
</p>

---  

## How It Works

Show your webcam a gesture and watch the hamster react!

- Hold up **two fingers** to trigger `two.jpg`.
- Give a **thumbs up** to trigger `ok.jpg`.
- Give a **thumbs down** to trigger `bad.jpg`.
- Raise your **index finger** to trigger `index.jpg`.
- Stick your **tongue out** to trigger `tongue.jpg`.

---   

## How to Run

```bash
git clone https://github.com/nourawadallah/hamster-gesture-cam.git
cd hamster-gesture-cam
pip install opencv-python mediapipe==0.10.10 numpy
python cam.py
```

Press `q` to quit.
