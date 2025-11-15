Yellow Color Detector — OpenCV Project

This project detects yellow-colored objects in real-time using a webcam feed. It uses computer vision techniques to identify the yellow color range, create a mask, and draw a bounding box around the detected object.

🚀 Features

Detects yellow objects from live webcam video

Automatically calculates HSV color range for accurate detection

Draws a rectangular box around yellow objects

Shows two windows:

Frame: original video with detection

Mask: black & white mask of the detected yellow area

📂 Files Included

util.py — Contains a helper function for generating HSV color limits

main/color_detector file — Runs the webcam and performs yellow detection

README.md — Project documentation

📌 Requirements

To run this project, you need:

Python 3.x

OpenCV

NumPy

Pillow (PIL)

Install all dependencies using:

pip install opencv-python numpy pillow

▶️ How to Run

Connect your webcam.

Run the main detection file:

python color_detector.py

Press Q anytime to exit.

🧠 How It Works (Short Explanation)

The webcam frame is converted from BGR to HSV format.

A yellow color range is calculated dynamically.

A mask is created to isolate the yellow region.

The mask is analyzed to find the bounding box.

A rectangle is drawn on the detected area in real-time.

📸 Output

A live video window showing the detected yellow area.

A mask window showing the extracted yellow region.

🙌 Contributions

Feel free to open issues or submit pull requests to improve this project.
