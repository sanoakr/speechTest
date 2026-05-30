# speechTest

[日本語](./README.ja.md) | English

A real-time Japanese speech recognition and sentiment analysis demo using Azure Cognitive Services, Flask, and Socket.IO.

## Features

- Real-time continuous speech recognition (Japanese) via Azure Speech SDK
- Sentiment analysis on recognized text via Azure Text Analytics
- Live results pushed to browser via WebSocket (Socket.IO)

## Requirements

- Python 3.8+
- Azure Cognitive Services subscription
  - Speech service (key + region)
  - Language service (key)
- Microphone

## Setup

```fish
pip install flask flask-socketio azure-cognitiveservices-speech azure-ai-textanalytics
```

Create `config.json` with your Azure credentials:

```json
{
  "AZURE_SPEECH_KEY": "your_speech_key",
  "AZURE_SERVICE_REGION": "japaneast",
  "AZURE_LANGUAGE_KEY": "your_language_key"
}
```

## Usage

```fish
flask run
```

Open [http://localhost:5000](http://localhost:5000) in your browser.

## Notes

This is a demo project. Do not commit `config.json` with real credentials.
