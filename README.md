# 🏋️ AI Bicep Curl Counter using Pose Estimation

---

## 📌 Project Description

This project is a real-time AI-powered posture recognition system that counts bicep curl repetitions using computer vision and pose estimation.

It uses your webcam to detect body landmarks, calculate elbow angles, and automatically count completed reps.

---

## 🚀 Features

- ✅ Real-time webcam feed  
- ✅ Human pose detection (33 landmarks)  
- ✅ Elbow angle calculation  
- ✅ Automatic repetition counter  
- ✅ Stage detection (UP / DOWN)  
- ✅ Live on-screen feedback  

---

## 🧠 How It Works

1. Webcam captures live video using OpenCV.  
2. MediaPipe detects body landmarks in real time.  
3. The angle between:
   - Left Shoulder  
   - Left Elbow  
   - Left Wrist  
   is calculated using trigonometry.  
4. Logic:
   - Angle > 160° → Arm is in **DOWN** position  
   - Angle < 30° → Arm is in **UP** position  
5. When movement transitions from DOWN → UP → Rep counter increments.  

Pose estimation is powered by Google’s MediaPipe framework.

---

## 🛠️ Technologies Used

- Python  
- OpenCV  
- MediaPipe  
- NumPy  

---

## 📷 Output

The application displays:

- Live webcam feed  
- Pose skeleton overlay  
- Elbow angle visualization  
- Repetition counter  
- Current movement stage  

---

## 👩‍💻 Author

**Deeksha Mohan**  

