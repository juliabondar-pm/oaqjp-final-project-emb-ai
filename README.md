# Final project: Emotion Detector

A web app that detects the main emotion in a text: joy, anger, sadness, fear or disgust.

Built as the final project of the IBM course "Build & Deploy AI Applications with Python & Flask" on Coursera, based on IBM's starter repository.

## How it works

1. The user types a sentence on the web page.
2. Flask sends it to the IBM Watson NLP service.
3. The app displays the five emotion scores and the dominant emotion.

Blank input returns a clear error message instead of crashing.

## Tech

Python, Flask, REST API, IBM Watson NLP, unittest, Pylint (10/10 on server.py)

## Note

The Watson service is only accessible from the IBM Skills Network lab, so the analysis does not run locally.
