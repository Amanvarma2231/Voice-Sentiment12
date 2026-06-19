# Voice Sentiment Analysis Dashboard

## 🎯 Project Overview
A Flask web application that analyzes voice recordings to detect emotions and sentiment patterns over time. The dashboard pinpoints exact times when emotions change and provides comprehensive visualization.

## ✨ Features
- **Real-time Voice Analysis**: Upload audio files (WAV, MP3, M4A)
- **Emotion Detection**: Identifies 6 emotions (Happy, Sad, Angry, Neutral, Excited, Calm)
- **Timeline Tracking**: Shows emotion changes with exact timestamps (minute:second)
- **Interactive Dashboard**: 4 different visualization charts
- **Sentiment Analysis**: Combines audio features with text sentiment
- **Sample Data**: Quick demo without uploading files
- **Download Results**: Export analysis as CSV

## 🚀 Live Deployment
**Application URL:** [Your Deployed URL Here]

**Test Credentials:**
- Use "Try Sample Analysis" for instant demo
- Upload any audio file for real analysis
- No login required

## 📊 Dashboard Components
1. **Emotion Distribution** - Pie chart showing emotion frequencies
2. **Emotion Timeline** - Line chart with confidence scores over time
3. **Sentiment Polarity** - Sentiment score trends
4. **Emotion Transitions** - Visual markers showing change points
5. **Detailed Timeline** - Table with exact timestamps for each emotion change

## 🛠️ Technology Stack
- **Backend**: Python, Flask, Librosa, SpeechRecognition
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5, Plotly.js
- **ML/NLP**: NLTK, TextBlob for sentiment analysis
- **Audio Processing**: Librosa, Pydub
- **Deployment**: Render (Python Web Service)

## 📁 Project Structure
voice-sentiment-dashboard/
├── app.py # Main Flask application
├── requirements.txt # Python dependencies
├── Procfile # Render deployment config
├── runtime.txt # Python version
├── static/ # Frontend assets
│ ├── css/style.css
│ └── js/scripts.js
├── templates/ # HTML templates
│ └── index.html
├── uploads/ # Temporary audio storage
└── utils/ # Core logic
└── audio_processor.py

text

## 🔧 Local Installation
```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/voice-sentiment-dashboard.git
cd voice-sentiment-dashboard

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run application
python app.py

# Open http://localhost:5000
🌐 Deployment
Deployed on Render using:

Build Command: pip install -r requirements.txt

Start Command: gunicorn app:app

Auto-deploy: On every git push to main

📈 Sample Analysis Results
https://via.placeholder.com/800x400.png?text=Voice+Sentiment+Analysis+Dashboard+Screenshot

✅ Requirements Met
Flask web application with upload functionality

Voice analysis with sentiment detection

Dashboard with emotion visualization

Pinpoints emotion changes with timestamps

Deployed on Render with public URL

Sample data for demonstration

Complete emotion charts and timeline

📞 Contact
Developer: Aman Varma
Email: amangurauli@gmail.com
GitHub: https://github.com/Amanvarma2231
Submission Date: February 9, 2026

