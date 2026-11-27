# 🚗 ParkWise – Smart Parking System

**Smart Parking for Smarter Cities**

ParkWise is an AI-powered Smart Parking Management System designed to help drivers find available parking spaces, reserve parking spots, make digital payments, and navigate to their destinations easily.

The project aims to reduce urban traffic congestion and improve parking management through Computer Vision, Machine Learning, and a user-friendly digital platform.

## ✨ Key Features

- **Smart Parking Search:** Find nearby parking spaces and check availability.
- **Parking Reservation:** Select parking spots and reserve them.
- **Digital Payments:** Proposed integration with bKash, Nagad, and card payments.
- **AI-Based Detection:** Proposed camera-based parking occupancy detection using YOLO/CNN.
- **ML Prediction:** Predict future parking availability.
- **Driver Dashboard:** Manage bookings, vehicles, and profiles.
- **Operator Dashboard:** Monitor parking occupancy, bookings, and revenue.
- **Admin Dashboard:** Manage users, operators, and system information.

## 🖥️ Project Preview

The repository includes an interactive HTML prototype featuring the Driver App and Operator/Admin dashboards.

### Screenshots

Add your screenshots inside a folder named `screenshots` in the repository.

| Driver Application | Operator Dashboard |
|---|---|
| ![Driver App](screenshots/driver-app.png) | ![Operator Dashboard](screenshots/operator-dashboard.png) |

| Admin Dashboard |
|---|
| ![Admin Dashboard](screenshots/admin-dashboard.png) |

## 🛠️ Technology Stack

**Current Prototype**
- HTML5
- CSS3
- JavaScript

**Proposed Full System**
- Frontend: React.js, React Native
- Backend: Python, Django REST Framework
- AI/ML: YOLO, TensorFlow, PyTorch, Scikit-learn
- Database: MySQL, Redis
- Mapping: Google Maps API / OpenStreetMap
- Payment: bKash, Nagad, Stripe

## 🏗️ System Architecture

ParkWise follows a Three-Tier Architecture:

1. **Presentation Layer:** Driver App and Operator/Admin Dashboards.
2. **Application Layer:** Parking detection, prediction, reservation, and payment processing.
3. **Data Layer:** User, vehicle, parking, reservation, and payment information.

## 📂 Repository Structure

```text
ParkWise/
│
├── index.html
├── group_5_final report.docx
├── screenshots/
│   ├── driver-app.png
│   ├── operator-dashboard.png
│   └── admin-dashboard.png
│
└── README.md
```

## 🚀 How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Run `index.html` in Google Chrome or any modern browser.
4. Explore the interactive Driver App and dashboards.

Alternatively, run:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## 📌 Implementation Status

The current repository contains:
- Interactive front-end prototype.
- Driver, Operator, and Admin interfaces.
- Project proposal and SRS documentation.
- System architecture and design documentation.

**Note:** Backend APIs, database connectivity, real-time camera detection, ML prediction, and actual payment integrations are planned components and are not implemented in the current HTML prototype.

## 📄 Project Documentation

For detailed information, refer to `group_5_final report.docx`, which includes the project proposal, SRS, use case diagrams, class diagram, ER diagram, sequence diagrams, and DFD.

---

**ParkWise – Find. Reserve. Park.** 🚗
