# 🧙‍♂️ Real-Time Invisibility Cloak using Python + OpenCV

Ever dreamed of disappearing like Harry Potter? This project brings that magic to life using computer vision! 🪄

## 🚀 Overview

This is a fun and advanced Computer Vision project that creates the illusion of invisibility using a colored cloak and a webcam. By detecting a specific color in real-time and replacing it with a pre-captured background, the cloak appears transparent — just like magic!



## 🧠 How It Works

1. **Capture Background**: A clean frame is captured before the cloak appears.
2. **Color Detection**: The cloak color (e.g., red) is detected using HSV color space.
3. **Masking & Replacement**: The cloak area is masked and replaced with the background.
4. **Real-Time Processing**: All operations run live using OpenCV and NumPy.

## 🛠️ Tech Stack

- Python
- OpenCV
- NumPy
- Jupyter Notebook / IDE
- Webcam (USB or built-in)

## 🌈 Features

- ✅ Real-time invisibility effect
- ✅ Customizable cloak color (just tweak HSV values)
- ✅ Noise reduction using morphological operations
- ✅ Simple controls:  
  - Press `b` to recapture background  
  - Press `ESC` to exit

## 📦 Installation

```bash
pip install opencv-python numpy
