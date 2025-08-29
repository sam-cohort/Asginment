# 📞 Call Quality Analyzer

This project is a Python-based system built in Google Colab that automatically analyzes a sales call recording to extract key quality metrics. It takes a raw audio file and generates a full report on speaker engagement, sentiment, and provides an actionable insight.

## ✨ Features

The analyzer processes a call recording and returns:
* **Talk-Time Ratio**: The percentage of time each person spoke.
* **Speaker Identification**: Automatically identifies the speakers by name if they introduce themselves.
* **Number of Questions**: Counts the total questions asked during the call.
* **Longest Monologue**: Finds the duration of the longest uninterrupted speaking turn.
* **Call Sentiment**: Determines if the overall sentiment is positive or negative.
* **Actionable Insight**: Provides a key takeaway for performance improvement.

---
## 🛠️ How It Works

The system follows a multi-step pipeline:
1.  **Audio Extraction**: Downloads the audio from a source link (e.g., YouTube).
2.  **Diarization**: Uses `pyannote.audio` to distinguish between speakers and timestamp their speaking turns (`who` spoke and `when`).
3.  **Transcription**: Employs `openai-whisper` to transcribe the entire conversation and get word-level timestamps (`what` was said and `when`).
4.  **Alignment & NLP**: Programmatically aligns the words with the speakers. It then uses `spaCy` for Named Entity Recognition to identify speaker names from introductions.
5.  **Analysis**: Calculates all the required metrics from the aligned, structured data.
6.  **Reporting**: Generates a clean, consolidated final report.

---
## 🚀 Usage

1.  Open the `.ipynb` file in Google Colab.
2.  Ensure the hardware accelerator is set to **T4 GPU** (`Runtime` -> `Change runtime type`).
3.  Add your Hugging Face token to the Colab Secrets Manager (🔑 icon) with the name `HUGGINGFACE_TOKEN`.
4.  Run all the cells from top to bottom to see the final analysis report.

---
## 📋 Example Output
======================================================= 
📞 FINAL CALL QUALITY ANALYSIS REPORT
📊 1. Talk-Time Ratio:

Sales Rep (Lauren): 80.5 seconds (55.5%)

Customer (John Smith): 64.5 seconds (44.5%)

❓ 2. Number of Questions Asked: 2

⏳ 3. Longest Monologue: 13.2 seconds

😊 4. Call Sentiment: POSITIVE

💡 5. Actionable Insight:
    The sales rep successfully used the limited-time '$50 off' promotion to create urgency and close the deal when the customer hesitated on price.

=======================================================