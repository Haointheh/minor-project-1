# PPE Detection System

A real-time Personal Protective Equipment (PPE) Detection System built using YOLOv8, FastAPI, and React. The system uses computer vision to identify workers and detect whether they are wearing essential safety equipment, particularly helmets and safety vests.

## Overview

Workplace safety is essential in environments such as construction sites and industrial facilities. Manually monitoring whether workers comply with PPE requirements can be time-consuming and inefficient.

This project aims to automate part of the safety monitoring process using object detection. The YOLOv8 model identifies people, helmets, and safety vests from visual inputs and detects potential PPE violations. The system provides a web-based interface for accessing detection results and managing recorded violations.

## Key Features

- **PPE Detection:** Detects helmets, safety vests, and people using YOLOv8.
- **Violation Identification:** Identifies potential cases of missing helmets and safety vests.
- **Object Detection:** Processes visual inputs and identifies relevant objects with bounding boxes.
- **Violation Management:** Stores detected violation records in an SQLite database.
- **Web Dashboard:** Provides a React-based interface for interacting with the system.
- **Backend API:** Uses FastAPI to handle frontend-backend communication.
- **Authentication:** Implements JWT-based authentication.
- **Admin Functionality:** Supports administrative access to system records.

## Detection Classes

The YOLOv8 model is trained to recognize the following five classes:

| Class | Description |
|---|---|
| `Person` | Detects individuals in the monitored environment. |
| `Helmet` | Detects safety helmets. |
| `Vest` | Detects safety vests. |
| `NoHelmet` | Identifies individuals without helmets. |
| `NoVest` | Identifies individuals without safety vests. |

## Technology Stack

| Component | Technologies |
|---|---|
| Object Detection | Python, YOLOv8 |
| Backend | FastAPI |
| Frontend | React |
| Database | SQLite |
| Authentication | JWT |
| Machine Learning | Computer Vision, Object Detection |

## System Architecture

The application follows a client-server architecture in which the React frontend communicates with the FastAPI backend through API endpoints.

The object detection component processes visual inputs using the trained YOLOv8 model. Detection results are used to identify potential PPE violations, which are recorded in the SQLite database for subsequent access through the application.

```text
        Visual Input
             |
             v
       YOLOv8 Model
             |
             v
      Object Detection
             |
             v
      PPE Classification
             |
             v
      Violation Identification
             |
             v
         FastAPI
             |
       +-----+------+
       |            |
       v            v
   SQLite DB    React Frontend
       |            |
       v            v
 Violation      Web Dashboard
  Records
```

## Model Performance

The YOLOv8 detection model achieved approximately **85% mAP (mean Average Precision)** during model evaluation.

*Note: The exact mAP variant (mAP@0.5 or mAP@0.5:0.95) should be specified based on the model evaluation results.*

## Database

The application uses SQLite to maintain violation records.

- Database: `violations.db`
- Stores recorded PPE violation information.
- Provides persistent storage for accessing violation records.

## Getting Started

### Prerequisites

- Python
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <project-directory>
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI development server:

```bash
uvicorn main:app --reload
```

The backend API will be available at:

`http://localhost:8000`

FastAPI interactive documentation:

`http://localhost:8000/docs`

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm run dev
```

### 4. Model Configuration

Ensure the trained YOLOv8 model weights are available at the model path configured in the backend before running detection.

## Future Improvements

- Improve detection accuracy under different lighting and environmental conditions.
- Extend PPE detection to support additional safety equipment.
- Introduce real-time camera-based workplace monitoring.
- Improve violation analytics and reporting.
- Enhance detection performance for crowded environments.

## Project Focus

This project demonstrates the practical application of computer vision and object detection in workplace safety monitoring, combining a YOLOv8 machine learning model with a FastAPI backend and React frontend.

**Core Areas:** Computer Vision · Object Detection · Machine Learning · Full-Stack Development
