# 📝 My Notes

A notes app built with **Flutter** and backed by a **FastAPI** server (Tutorial 7). The app interface is in Hebrew.

<img width="800" alt="Assignment requirements and app screen" src="https://github.com/user-attachments/assets/fa2008b1-c5a8-4f39-a905-6442d574344a" />

## ✨ Features

- Load all notes from the server and refresh the list
- Add a new note
- Delete a note by tapping the trash icon
- Show an error message when a server request fails

## 🔌 API

| Method | Path | Description |
|---|---|---|
| GET | `/` | Health check |
| GET | `/notes` | List all notes |
| GET | `/notes/{note_id}` | Get a single note |
| POST | `/notes` | Add a note |
| DELETE | `/notes/{note_id}` | Delete a note |

Notes are stored in memory only and reset when the server restarts.

## 🚀 Getting Started

```bash
# 1. Server (Swagger: http://127.0.0.1:8000/docs)
cd server
py run.py          # Windows
python3 run.py     # Mac / WSL

# 2. App (new terminal, project root)
flutter pub get
flutter run -d chrome
```

## 📁 Project Structure

| File | Role |
|---|---|
| `lib/main.dart` | Notes screen |
| `lib/api.dart` | Server communication |
| `server/main.py` | FastAPI server |
| `server/run.py` | One-command setup and launch |
