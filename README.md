# 3D Hand Tracker

This project uses your webcam, OpenCV, and Mediapipe to track your hands and render a 3D shape (Cube, Pyramid, or Sphere). You can control the size, rotation, and position of the 3D shapes using your hand's position, and index/thumb distance and angle.

## Features
- **Track hand movements** in real-time.
- **Resize:** Change shape scale by moving your index finger and thumb further apart or closer together.
- **Rotate:** The shape spins gracefully, but respects the angle of your fingers as well as the position of your hand on the screen.
- **Change Shape:** Use your index finger tip to "click" (hover over) the shape buttons (CUBE, PYRAMID, SPHERE) visible at the top of the webcam feed.

## Setup Instructions

1. **Activate the virtual environment**:
   ```bash
   source venv/bin/activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the tracker**:
   ```bash
   python main.py
   ```

## Usage
- Open your hand with index finger and thumb.
- The distance between your index and thumb will **resize** the shape.
- The angle between them will **rotate** it in the Z-axis.
- Moving your hand to different parts of the screen will affect X and Y rotations.
- Move your index finger to the buttons on the top left/center to **change** the 3D shape.
- Press `ESC` to exit the window.
