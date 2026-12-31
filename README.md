# Final Project - Emotion Detector

AI-based web application that detects the emotions (anger, disgust, fear, joy and sadness)
expressed in customer feedback, built with the Watson NLP library and deployed with Flask.

## Structure

- `EmotionDetection/`: Python package with the `emotion_detector` function
- `server.py`: Flask web server
- `test_emotion_detection.py`: unit tests
- `templates/`, `static/`: web interface

## Run

```bash
python3 -m pip install requests flask
python3 test_emotion_detection.py
python3 server.py
```

Then open http://localhost:5000. The Watson NLP service is only reachable from the
IBM Skills Network lab environment.
