# Adding Audio + Video to Your Text Emotion App

## What you get

3 new files to drop into your existing project folder:

```
your-project/
├── train_model.py          ← your original (unchanged)
├── app.py                  ← your original (unchanged)
├── saved_model/            ← your trained model (unchanged)
│
├── audio_emotion.py        ← NEW — audio emotion module
├── video_emotion.py        ← NEW — video/image emotion module
├── app_multimodal.py       ← NEW — unified app with 3 tabs
└── requirements.txt        ← UPDATED — add new dependencies
```

---

## Setup (2 steps)

### Step 1 — Install new dependencies
```bash
pip install librosa soundfile speechbrain torchaudio opencv-python deepface tf-keras
```

### Step 2 — Run the new app
```bash
streamlit run app_multimodal.py
```

Your original `app.py` still works exactly as before. Nothing is changed.

---

## What each file does

### audio_emotion.py
- Loads audio (WAV / MP3 / M4A / FLAC / OGG)
- Extracts features using **Librosa**: MFCC, pitch, tempo, energy, ZCR
- Classifies using **SpeechBrain WAV2Vec2-IEMOCAP** (downloads on first run)
- Falls back to rule-based acoustic classifier if SpeechBrain unavailable
- Returns same `[{emotion, probability, emoji}]` format as your `predict_emotions()`

### video_emotion.py
- Samples up to 30 frames evenly from any video
- Detects faces using **OpenCV Haar Cascade**
- Runs **DeepFace** emotion analysis on each frame
- Averages scores across all frames → dominant emotion
- Also handles single images (JPG / PNG)
- Returns same result format

### app_multimodal.py
- Tab 1 📝 **Text** — your EXACT original UI, zero changes
- Tab 2 🎙️ **Audio** — upload or record audio, see emotion + audio features
- Tab 3 🎥 **Video / Image** — upload video/image or take webcam photo

---

## Supported formats

| Modality | Formats |
|----------|---------|
| Audio    | WAV, MP3, M4A, FLAC, OGG |
| Video    | MP4, AVI, MOV, MKV, WEBM |
| Image    | JPG, PNG, WEBP |

---

## First run note

SpeechBrain will download ~300MB of model weights on first run.
They are saved to `saved_model/speechbrain_emotion/` so it only happens once.

DeepFace downloads FER+ weights (~50MB) on first use automatically.

---

## Emotions detected per modality

| Emotion     | Text ✓ | Audio ✓ | Video ✓ |
|-------------|--------|---------|---------|
| anger/angry | ✅     | ✅      | ✅      |
| joy/happy   | ✅     | ✅      | ✅      |
| sadness/sad | ✅     | ✅      | ✅      |
| neutral     | ✅     | ✅      | ✅      |
| fear        | ✅     | ✅      | ✅      |
| surprise    | ✅     | ✅      | ✅      |
| disgust     | ✅     | ❌      | ✅      |
| calm        | ❌     | ✅      | ❌      |
| + 20 more   | ✅     | ❌      | ❌      |
