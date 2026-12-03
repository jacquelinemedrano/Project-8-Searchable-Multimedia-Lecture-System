# Group 8: Searchable Multimedia Lecture System

A multimedia application that combines lecture videos, slides, audio, and transcript information into a more organized and searchable learning experience.

## Project Overview

The Searchable Multimedia Lecture System is designed to make recorded lectures easier to navigate and review. The application processes lecture videos into smaller scenes, extracts representative frames, and generates timestamped transcripts to help users locate specific lecture content.

The project uses a React frontend, Flask backend, and SQLite database to manage lecture information and multimedia processing.

## Features

- **Lecture Upload:** Upload lecture videos in MP4, MOV, AVI, MKV, and WEBM formats.
- **Video Scene Detection:** Identify scene changes and generate timestamps using PySceneDetect.
- **Frame Extraction:** Extract representative video frames using OpenCV.
- **Audio Transcription:** Extract audio and generate timestamped transcripts using FFmpeg and Faster-Whisper.
- **Transcript Search:** Search transcript text for specific words or phrases.
- **Lecture Management:** Retrieve and delete uploaded lectures and their associated data.
- **Slide Processing:** Extract individual PDF pages as images using PyMuPDF.
- **Multimedia Retrieval:** Retrieve lecture videos, detected scenes, slide images, and transcript segments through the backend API.

## Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript, HTML, CSS |
| Frontend Tools | Vite, Oxlint |
| Backend | Python, Flask |
| Database | SQLite, Flask-SQLAlchemy |
| Video Processing | PySceneDetect, OpenCV |
| Audio Processing | FFmpeg, PyAV, Faster-Whisper |
| PDF Processing | PyMuPDF |
| Testing | Pytest |


## Installation and Setup

### Prerequisites

- Python
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Project-8-Searchable-Multimedia-Lecture-System
```

### 2. Set Up the Backend

```bash
cd backend

python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

Start the Flask server:

```bash
python run.py
```

The backend runs at `http://127.0.0.1:5000`.

### 3. Set Up the Frontend

Open a second terminal from the project root:

```bash
cd frontend

npm install
npm run dev
```

The frontend runs at `http://localhost:5173`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check backend status |
| POST | `/api/lectures/uploads` | Upload and process a lecture video |
| GET | `/api/lectures` | Retrieve all lectures |
| GET | `/api/lectures/<id>` | Retrieve a specific lecture |
| GET | `/api/lectures/<id>/video` | Retrieve a lecture video |
| GET | `/api/lectures/<id>/scenes` | Retrieve detected scenes |
| GET | `/api/lectures/<id>/slides` | Retrieve slide information |
| GET | `/api/lectures/<id>/slides/<number>/image` | Retrieve a slide image |
| GET | `/api/lectures/<id>/transcript` | Retrieve transcript segments |
| GET | `/api/lectures/<id>/search?q=<query>` | Search lecture transcripts |
| DELETE | `/api/lectures/<id>` | Delete a lecture and associated data |

## Testing

Backend automated tests use Pytest.

From the `backend` directory, run:

```bash
pytest
```

To run individual test files:

```bash
pytest tests/test_routes.py
pytest tests/test_transcription.py
```

## Known Limitations

- PDF slide extraction is implemented, but PDF uploads are not yet integrated into the lecture upload API.
- Scene detection may require threshold adjustments for lectures with similar or gradually changing slides.
- Video processing and transcription run during the upload request, which can increase upload processing time.
- Additional frontend integration is needed to provide a fully synchronized video, slide, and transcript experience.
- Further transcription benchmarking and performance evaluation are needed.

## Team Contributions

| Team Member | Contributions |
|---|---|
| Jackie Medrano | Flask backend, database, API routes, video scene detection, frame extraction, PDF slide extraction, and backend testing. |
| Hannah Lai | React frontend, user interface, and upload functionality. |
| Isaiah Obaseki | Audio extraction and transcription with experiments. |

## Course Information

**Course:** CS 4372 – Introduction to Digital Media (Fall 2026)
