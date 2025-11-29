🎚️ Hand Gesture Volume Control using OpenCV + MediaPipe

Control your system volume using just your fingers!
This project uses hand-tracking powered by MediaPipe, combined with OpenCV and PyCAW to change system audio levels based on the distance between your thumb and index finger.

✨ Features

🖐️ Real-time hand tracking using MediaPipe

🔊 Gesture-based system volume control

📉 Smooth & stable volume adjustments

🧩 Works with any webcam

🎥 On-screen visualization (finger markers + volume bar + FPS)

🎥 How It Works

The system measures the distance between:

Thumb Tip (Landmark 4)

Index Finger Tip (Landmark 8)

Then it maps that distance to your system's volume range:

Finger Distance	Volume Level
Small distance	🔈 Low volume
Large distance	🔊 High volume

A smooth interpolation ensures stable, non-jittery changes.
You also get a live volume bar and FPS counter displayed on screen.

🛠️ Technologies Used

Python 3.x

OpenCV – video capture & rendering

MediaPipe – hand landmark detection

PyCAW – audio control (Windows only)

NumPy – interpolation & math utilities

📦 Installation

Install required packages:

pip install -r requirements.txt


⚠️ Note: PyCAW works only on Windows, since it controls the Windows Core Audio API.

▶️ Usage

Run the script:

python volume_control.py


Controls:

Move your thumb and index finger together → volume decreases

Spread them apart → volume increases

Press Q to quit

🧠 Future Improvements

Add gesture-based mute/unmute

Support for Linux & macOS audio APIs

Add UI calibration mode

Implement multi-hand controls


❤️ Credits

Built using the power of:

Google’s MediaPipe

Microsoft’s PyCAW

OpenCV community