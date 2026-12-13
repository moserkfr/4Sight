# 4Sight: Smart Attendance System

Real-time attendance by face recognition. An **ESP32-CAM** streams video over Wi-Fi to a **Python** server, which recognises enrolled faces and logs attendance. A **React + TypeScript** dashboard shows who is present.

## Features
- **Live recognition** with `dlib` / `face_recognition` on the ESP32-CAM's MJPEG stream
- **Wireless camera**: the ESP32-CAM serves its stream at `http://<camera-ip>/stream`
- **No double marking**: a student is logged at most once every 60 seconds
- **Dashboard**: present/absent list with time and match confidence, served from `/api/attendance`
- **CSV log**: `data/attendance.csv`, with an optional Excel export

## How it works

```
ESP32-CAM ──Wi-Fi MJPEG──► recognize.py ──► face_recognition (match vs enrolled encodings)
                               │                       │
                               │                       └─► data/attendance.csv
                               └─ Flask :5000 /api/attendance ──► React dashboard
```

A face counts as a match when its distance to the closest enrolled face is below 0.6. The confidence shown is `1 − distance`.

## Tech stack
- **Hardware**: ESP32-CAM (AI-Thinker)
- **Backend**: Python, Flask, OpenCV, face_recognition (dlib), pandas
- **Frontend**: React (Vite), TypeScript

## Project structure
```text
4Sight/
├── code/
│   ├── enroll_faces.py   # encode enrolled faces → data/encodings/student_encodings.pkl
│   ├── recognize.py      # stream reader, recognition loop and Flask API
│   └── convert.py        # attendance.csv → attendance.xlsx
├── data/
│   ├── students.csv      # master list (column: name)
│   └── attendance.csv    # attendance log (created and appended automatically)
├── esp32/esp32_stream/   # Arduino sketch for the camera
├── react-app/            # dashboard
└── requirements.txt
```

## Run it

1. **Camera.** Open `esp32/esp32_stream/esp32_stream.ino` in the Arduino IDE, set `ssid` and `password` to your Wi-Fi, and flash it to the ESP32-CAM. Note the IP address it prints on the serial monitor.
2. **Python setup.**
   ```bash
   pip install -r requirements.txt   # dlib needs CMake and a C++ compiler
   ```
3. **Enroll faces.** Create `static/student_images/` and add one clear photo per person, named `<name>.jpg`. Add the same names to `data/students.csv`. Then run:
   ```bash
   cd code
   python enroll_faces.py
   ```
4. **Start recognition.** In `code/recognize.py`, set `ESP32_STREAM_URL` to `http://<camera-ip>/stream`, then run:
   ```bash
   python recognize.py
   ```
   A preview window opens and the API starts on `http://localhost:5000`.
5. **Dashboard.**
   ```bash
   cd react-app
   npm install
   npm run dev
   ```

## Privacy
Face photos and encodings are personal data. `static/student_images/` and `data/encodings/` are git-ignored so they never get committed. Only enroll people who have agreed to it.

## License
MIT
