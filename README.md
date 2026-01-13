# 🎙️ Real-Time Speech-to-Text API (Faster-Whisper)

A **production-ready Speech-to-Text API** built with **Django** using **SYSTRAN’s Faster-Whisper** for fast and accurate transcription of audio files.

## 🚀 Highlights

- Real-time audio transcription (MP3 / WAV)
- High-performance inference using **Faster-Whisper**
- Simple REST API interface
- Input audio persistence for traceability

## 🧠 What This Project Demonstrates

- Deploying speech models as scalable APIs
- Handling audio ingestion and preprocessing
- Integrating ML inference into backend services
- Building ML-powered Django APIs

## 🛠️ Tech Stack

- Python  
- Django  
- Faster-Whisper (SYSTRAN)  
- REST API

## 📥 API Behavior

- Accepts audio file via POST request with key: `file`
- Supported formats: `.mp3`, `.wav`
- Stores uploaded files in `/uploaded_files`
- Returns transcription as a string response

## ⚙️ How to Run

Install dependencies:
```bash
pip install -r requirements.txt
```

Run Django server:
```bash
python manage.py runserver
```

(Optional Django commands)
```bash
python manage.py migrate
python manage.py makemigrations
```


---

```md
## 📌 Use Cases

- Call center transcription
- Voice assistants
- Meeting and interview transcription
- Speech analytics pipelines
```
