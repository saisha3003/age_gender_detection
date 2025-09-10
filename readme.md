# Real-Time Age and Gender Detection 🎥👤

This project is a simple real-time application that detects faces from your webcam and predicts the **age** and **gender** of the person using a deep learning model.  

I built this to explore computer vision and get hands-on with OpenCV and pre-trained models.

---

## ✨ Features
- Detects faces from webcam in real-time  
- Predicts **Gender** (Male/Female)  
- Predicts **Age Range** (e.g., 18–25, 26–35, etc.)  
- Uses pre-trained deep learning models with OpenCV  

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/age-gender-detection.git
   cd age-gender-detection
   ```

2. Install dependencies:
   ```bash
   pip install opencv-python
   ```

   (You may also need `numpy` if not already installed.)

3. Download the model files (face detector, age, and gender models) and place them inside the project folder.  
   - `opencv_face_detector_uint8.pb`  
   - `opencv_face_detector.pbtxt`  
   - `age_deploy.prototxt` & `age_net.caffemodel`  
   - `gender_deploy.prototxt` & `gender_net.caffemodel`

4. Run the project:
   ```bash
   python Real_time_gender_age_detection.py
   ```

5. Press **`q`** to quit the webcam window.

---

## 📂 Project Structure
```
📁 age-gender-detection
│── Real_time_gender_age_detection.py   # Main script
│── models/                             # Store model files here
│── README.md
```

---

## 📸 Demo
(You can add a screenshot or GIF of the project running here later.)

---

## 📝 Notes
- The model is not 100% accurate since it’s trained on limited data, but it works decently in real-time.  
- I did this project mainly for **learning purposes**.  

---

## 💡 Future Improvements
- Improve accuracy by training with a larger dataset  
- Add emotion detection  
- Build a small GUI instead of plain webcam feed  

---

## 🙌 Acknowledgements
Pre-trained models are from the OpenCV repository.
