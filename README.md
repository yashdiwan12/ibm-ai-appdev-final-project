<h1 align="center"> IBM Full Stack Software Developer Certificate <br> Developing AI Applications with Python and Flask </h1>

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python Badge"/>
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask Badge"/>
</div>

## Emotion Detector

This is the final project within the course, **"Developing AI Applications with Python and Flask"** in the IBM Full Stack Software Developer Certificate. The objective of this project is to develop an AI-based Flask Web Application which allows a user to provide a text string as input and receive a response from the AI indicating the emotion conveyed in that text.

More information about the course can be found [here](https://www.coursera.org/learn/python-project-for-ai-application-development/).

---

## Features

- **Text Analysis**: Users can input text to be analyzed for emotions.
- **Emotion Detection**: Identifies the primary emotion from a set of 5 emotions: `anger`, `disgust`, `fear`, `joy`, and `sadness`.
- **Dominant Emotion Recognition**: Calculates and displays the dominant emotion with confidence scores.
- **Error Handling**: Handles invalid text inputs gracefully.
- **Web Interface**: Simple and intuitive web interface powered by Flask and HTML.

## 🛠️ Technologies Used

- **Backend**: Python, Flask
- **Frontend**: HTML, CSS, JavaScript (Static & Templates)
- **AI/ML**: API integration via `requests` for emotion detection
- **Testing**: Python's built-in `unittest` for verifying the emotion detection functionality.

## 📂 Project Structure

```text
ibm-ai-appdev-final-project/
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py      # Core logic for emotion analysis
├── screenshots/                  # Project screenshots
├── static/                       # Static files (CSS, JS)
├── templates/
│   └── index.html                # Main frontend view
├── server.py                     # Flask application entry point
├── test_emotion_detection.py     # Unit tests
├── requirements.txt              # Project dependencies
└── README.md                     # Project documentation
```

## Installation & Setup

Follow these steps to run the application locally:

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd ibm-ai-appdev-final-project
   ```

2. **Set up a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   Ensure you have all the required packages installed.
   ```bash
   pip install -r requirements.txt
   pip install flask
   ```

4. **Run the Flask application:**
   ```bash
   python server.py
   ```

5. **Access the application:**
   Open your web browser and navigate to:
   ```text
   http://localhost:5000/
   ```

##  Testing

To run the unit tests and verify the emotion detection logic, execute the following command in your terminal:

```bash
python test_emotion_detection.py
```

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to check out the issues page if you want to contribute.
