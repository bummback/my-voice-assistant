# Voice Assistant

Offline voice assistant using Python (Vosk) for speech recognition and Go for command processing.

## How it works

Python captures microphone → Vosk recognizes speech → sends text to Go via pipe → Go processes commands

## Project structure

src/python/ # speech recognition
src/go/ # command processing
models/ # Vosk models


## Current status

Basic project structure created. Nothing functional yet.

## Next steps

- Connect Vosk to microphone
- Set up Python-Go pipe communication
- Add basic voice commands

