# Manga AI Translator

Backend API that translates manga pages from any language into Arabic. Status: early skeleton. The server runs, the translation pipeline is not built yet.

## Install

```bash
pip install -r requirements.txt
```

## Run

```bash
uvicorn main:app --reload
```

The API is then at http://127.0.0.1:8000 and interactive docs at http://127.0.0.1:8000/docs

## Endpoints

- `GET /` returns `{"status":"online","message":"Manga AI Translator server is running"}`
- `GET /health` returns `{"ok": true}`

## Roadmap

- Upload a manga page (image) endpoint
- Detect text bubbles and run OCR (any source language)
- Translate the text into Arabic
- Draw the translated Arabic text back onto the page (right-to-left text, needs an Arabic font and shaping)
- Return the translated image
