# RoadSafe – Deep Learning-Based Pothole Detection System

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20Framework-000000?style=flat-square&logo=flask&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Live Application:** [https://adilbasha-roadsafe-pothole-app.hf.space](https://adilbasha-roadsafe-pothole-app.hf.space)  
**Research Publication:** [IJSIET Vol. 4, 2026 – Research Paper (PDF)](https://www.ijsiet.org.in/vol42026/2.pdf)

---

## Project Overview

**RoadSafe** is a full-stack, deep learning-based web application for automated road pothole detection, severity classification, and repair urgency estimation. Built with **Flask**, **YOLOv8**, **OpenCV**, and **SQLite**, the system enables users and municipal administrators to detect potholes from uploaded images, videos, and live camera streams, log GPS-tagged reports, and monitor road maintenance status through an interactive map and admin dashboard.

---

## Problem Statement

Road surface defects such as potholes pose significant risks to vehicle safety, traffic flow, and infrastructure longevity. Traditional manual road inspection methods are slow, labor-intensive, subjective, and difficult to scale across large road networks. There is a need for an automated, accessible, and real-time system capable of identifying potholes, estimating their severity, and prioritizing repairs.

## Proposed Solution

RoadSafe provides an end-to-end computer vision and web reporting pipeline:
- **Automated Detection:** Uses a custom-trained **YOLOv8** (`best.pt`) object detection model to localize potholes in images, videos, and live camera frames.
- **Severity & Urgency Estimation:** Classifies detected potholes into **Small**, **Medium**, and **Large** categories based on bounding-box dimensions and computes an overall repair urgency level (**Low**, **Medium**, **High**).
- **Geospatial Reporting:** Captures GPS coordinates and reverse-geocoded addresses to plot pothole reports on an interactive **Leaflet.js** map.
- **Role-Based Management:** Supports user authentication via **Google OAuth 2.0** and an **Admin Dashboard** for reviewing reports and updating repair statuses.

---

## Key Features

- **Image & Video Pothole Detection:** Upload road images or videos for automated YOLOv8 inference with annotated visual outputs.
- **Real-Time Camera Detection:** Live frame-by-frame pothole detection via browser webcam/camera feed (`/live` and `/detect_frame`).
- **Pothole Counting & Severity Classification:** Counts total potholes and categorizes each detection as Small, Medium, or Large.
- **Repair Urgency Estimation:** Automatically assigns Low, Medium, or High repair urgency based on pothole count and severity.
- **User Authentication:** Secure sign-in using Google OAuth 2.0 (`google-auth`) with session management.
- **Detection History & Analytics:** Personal user dashboard displaying past detections, severity breakdowns, and saved locations.
- **Location-Based Reporting:** Interactive Leaflet.js road map (`/map`, `/live_road_map`) displaying reported pothole locations and addresses.
- **Admin Dashboard:** Dedicated admin portal (`/admin-login`, `/admin-dashboard`) to inspect all user reports and update repair status (`Reported`, `In Progress`, `Resolved`).

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.9+, Flask, SQLite |
| **Deep Learning & Vision** | PyTorch, Ultralytics YOLOv8, OpenCV (`opencv-python-headless`), NumPy |
| **Frontend** | HTML5, CSS3, JavaScript, Leaflet.js, Boxicons |
| **Authentication** | Google OAuth 2.0 (`google-auth`, `google-auth-oauthlib`, `google-auth-httplib2`) |
| **Deployment** | Docker, Hugging Face Spaces |

---

## System Architecture

```text
User / Admin Browser
   │
   ├──► Flask Web Server (app.py)
   │       ├──► Authentication (Google OAuth 2.0 / Admin Session)
   │       ├──► Inference Engine (Ultralytics YOLOv8 - best.pt + OpenCV)
   │       ├──► Severity & Urgency Classifier
   │       └──► SQLite Database (users.db: potholes, reports, admins)
   │
   └──► Interactive Map (Leaflet.js + /api/all_reports)
```

---

## Application Workflow

1. **Authentication:** Users sign in via Google OAuth 2.0; administrators sign in via `/admin-login`.
2. **Input Submission:** Users upload an image/video on `/detect` or stream live camera frames on `/live`.
3. **YOLOv8 Inference:** The backend runs `best.pt` on the input, draws bounding boxes, and saves the annotated output to `static/predictions/`.
4. **Severity & Urgency Analysis:** Each detected bounding box is categorized (Small, Medium, Large) and aggregated into an urgency rating.
5. **Geospatial Logging:** Users attach GPS coordinates (with address lookup) and submit the report to SQLite.
6. **Monitoring & Resolution:** Reports appear on the live road map and Admin Dashboard, where admins can track and update repair statuses.

---

## Model Training, Evaluation & Comparison

The RoadSafe project evaluated multiple deep learning architectures for pothole detection, including **YOLOv8**, **Faster R-CNN**, **VGG16**, **MobileNetV2**, and **CNN**-based approaches, as documented in the accompanying research publication. **YOLOv8** (`best.pt`, ~12.3 MB) was selected for production deployment due to its balance of real-time inference speed and detection performance.

> For detailed quantitative metrics, dataset specifications, and comparative evaluation tables, refer to the published paper: [IJSIET Vol. 4, 2026 – Research Paper (PDF)](https://www.ijsiet.org.in/vol42026/2.pdf).

---

## Pothole Severity Classification

Detected potholes are classified into three severity levels based on bounding-box area/dimensions relative to the frame:

| Severity Level | Description |
| :--- | :--- |
| **Small** | Minor surface cracks or small-area potholes |
| **Medium** | Moderate road damage requiring scheduled maintenance |
| **Large** | Severe, wide-area potholes posing immediate traffic hazards |

Repair urgency (**Low**, **Medium**, **High**) is derived from the number and severity distribution of detected potholes in a given submission.

---

## Project Structure

```text
RoadSafe-GitHub-Ready/
├── app.py                      # Main Flask application, routes, and YOLOv8 inference
├── backfill_addresses.py       # Utility script to backfill missing addresses in reports
├── best.pt                     # Trained YOLOv8 pothole detection weights
├── Dockerfile                  # Container configuration for Hugging Face Spaces / Docker
├── requirements.txt            # Python dependencies
├── .gitignore                  # Git ignore rules for secrets, DBs, and temp files
├── README.md                   # Project documentation
├── static/
│   ├── css/
│   │   └── style.css           # Application stylesheet
│   ├── icon.png                # Application icon
│   ├── manifest.json           # Web app manifest
│   ├── predictions/            # Generated detection outputs (gitignored)
│   └── uploads/                # Uploaded user media (gitignored)
└── templates/
    ├── about.html
    ├── admin_dashboard.html
    ├── admin_login.html
    ├── base.html
    ├── dashboard.html
    ├── detect.html
    ├── features.html
    ├── index.html
    ├── live_road_map.html
    ├── login.html
    ├── map.html
    └── signup.html
```

---

## Installation & Local Setup

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd RoadSafe-GitHub-Ready
```

### 2. Create a Virtual Environment (Recommended)
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Set the required environment variables in your shell or a local `.env` file (never commit `.env` to Git):

| Variable | Required | Description |
| :--- | :--- | :--- |
| `FLASK_SECRET_KEY` | Recommended | Secret key for Flask session signing (auto-generated if omitted) |
| `GOOGLE_CLIENT_ID` | Optional | Google OAuth 2.0 Client ID for Google Sign-In |
| `ADMIN_USERNAME` | Optional | Initial admin username created on first database initialization |
| `ADMIN_PASSWORD` | Optional | Initial admin password created on first database initialization |

### 5. Run the Application
```bash
python app.py
```
The application will automatically initialize a fresh `users.db` SQLite database on startup and start the server.

---

## Deployment

The repository includes a `Dockerfile` configured for **Hugging Face Spaces** (port `7860`):
- Installs system dependencies (`libgl1-mesa-glx`, `libglib2.0-0`) for OpenCV.
- Installs Python packages from `requirements.txt`.
- Creates `static/uploads` and `static/predictions` with write permissions.
- Launches `python app.py`.

---

## Research Publication

This system is backed by the following peer-reviewed publication:
- **Title:** RoadSafe – Deep Learning-Based Pothole Detection System
- **Publication:** International Journal of Scientific Innovations in Engineering and Technology (IJSIET), Vol. 4, 2026
- **Paper Link:** [https://www.ijsiet.org.in/vol42026/2.pdf](https://www.ijsiet.org.in/vol42026/2.pdf)

---

## Future Improvements

- Password hashing (e.g., `werkzeug.security` / `bcrypt`) for admin accounts.
- Automated PDF/CSV report export for municipal authorities.
- Mobile-native offline detection support via ONNX / TensorFlow Lite.
- Multi-class road defect detection (cracks, faded lane markings, waterlogging).
