# speechTest

[English](./README.md) | 日本語

Azure Cognitive Services・Flask・Socket.IO を使ったリアルタイム日本語音声認識・感情分析デモ。

## 機能

- Azure Speech SDK による日本語のリアルタイム連続音声認識
- Azure Text Analytics による認識テキストの感情分析
- WebSocket (Socket.IO) でブラウザにリアルタイム結果を配信

## 必要環境

- Python 3.8+
- Azure Cognitive Services サブスクリプション
  - Speech サービス（キー + リージョン）
  - Language サービス（キー）
- マイク

## セットアップ

```fish
pip install flask flask-socketio azure-cognitiveservices-speech azure-ai-textanalytics
```

Azure の認証情報を `config.json` に記載:

```json
{
  "AZURE_SPEECH_KEY": "your_speech_key",
  "AZURE_SERVICE_REGION": "japaneast",
  "AZURE_LANGUAGE_KEY": "your_language_key"
}
```

## 使い方

```fish
flask run
```

ブラウザで [http://localhost:5000](http://localhost:5000) を開く。

## 注意

デモ用プロジェクトです。実際の認証情報が入った `config.json` はコミットしないでください。
