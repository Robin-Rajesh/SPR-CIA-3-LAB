# 🎙️ DTW Speech Comparison and Online vs Offline Speech-to-Text

A speech pattern recognition assessment (CIA 3) that compares two recordings of the same sentence spoken at different speeds, and compares online and offline speech-to-text engines.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![librosa](https://img.shields.io/badge/librosa-audio-4B8BBE)
![Whisper](https://img.shields.io/badge/Whisper-tiny-412991)

## 🧪 What the notebook covers

1. **Recording**: the sentence *"Search for news articles"* recorded at normal and rapid speed.
2. **Dynamic Time Warping (DTW)**: extracts MFCCs from both recordings and aligns them with DTW.
3. **Visualization**: plots the DTW cost matrix, warping path, time-alignment curve and aligned MFCCs.
4. **Online STT**: Google Cloud Speech-to-Text, which was unavailable during the test. This failure is used to simulate an internet outage.
5. **Offline STT**: transcription with `openai/whisper-tiny`, run locally.
6. **Comparison**: which approach suits small command-set systems, and why offline STT matters when connectivity is unreliable.

## 📂 Files

- `2448542_SPR_CIA3.ipynb`: the notebook (written for Google Colab)
- `2448542 cia3.pdf`: the written report

## 🚀 Running

Open the notebook in Google Colab and upload `normal_speed.wav` and `rapid_speed.wav` recordings to `/content/`.
