# 👁️ AI-Powered Eye-Tracking Mouse for Accessibility

An advanced computer vision application developed using Python and OpenCV. This project serves as an accessibility tool designed for paralysis patients, allowing them to control the physical hardware mouse cursor entirely through eye movements and execute clicks via extended blinks.

## 🛠️ Key Features
* **Real-time Gaze Tracking:** Leverages OpenCV's Haar Cascade models to locate and track eye matrices instantly.
* **Hardware Interactivity:** Uses PyAutoGUI to map localized eye center coordinates directly to global screen pixel resolutions.
* **Intelligent Blink Clicker:** Features an AI timing logic that measures eyelid occlusion duration to trigger hardware left-clicks dynamically without false positives.

## 💻 Tech Stack
* **Language:** Python 3.14+
* **Libraries:** OpenCV (`cv2`), PyAutoGUI, Time

## 🚀 How to Run Locally
1. Clone this repository or download the project folder.
2. Ensure you have the localized cascade templates (`haarcascade_frontalface_default.xml` and `haarcascade_eye.xml`) in the root directory.
3. Install the dependencies:
   ```bash
   pip install opencv-python pyautogui
