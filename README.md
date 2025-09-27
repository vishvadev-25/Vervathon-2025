# Vervathon-2025
Interactive AI Avatar for Document Summaries
An advanced full-stack application featuring an interactive AI avatar that provides real-time summaries of documents, webpages, and presentations. Users can upload various file types or provide a URL, receive an AI-generated summary, and then have a spoken, multi-language conversation with the avatar about the document's contents.

Features
Multi-Source Input: Process documents from various sources, including:

PDF (.pdf)

Microsoft Word (.docx)

PowerPoint (.pptx)

Live Web URLs

AI-Powered Summarization: Leverages the Google Gemini API for fast and accurate text summarization.

Interactive Chatbot: Engage in a follow-up conversation with the avatar to ask questions and get answers based on the document's content.

Multi-Language Speech Synthesis: Translate and listen to the summary in multiple languages (English, Spanish, Hindi, French, German, Japanese, and Tamil).

Video Avatar Synchronization: A speaking avatar video is synchronized with the generated audio for a realistic experience.

Full Playback Control: Includes Speak, Pause, and Resume functionality for the audio output.

Downloadable Summaries: Easily download a text file of the generated summary.

Modern UI: A sleek, attractive, and responsive 3-column interface built with React and modern CSS.

Tech Stack
Component	Technology
Backend	Python, FastAPI, Google Gemini API, gTTS, PyPDF2, python-docx, python-pptx, Requests, BeautifulSoup
Frontend	React.js, Axios, CSS (Grid Layout), React Icons

Export to Sheets
Setup and Installation
To get this project running locally, follow these steps.

Prerequisites
Node.js and npm: Download here

Python 3.8+: Download here

A Google Gemini API Key: Get one from Google AI Studio.

Backend Setup (avatar-backend)
Navigate to the backend folder:

Bash

cd avatar-backend
Create and activate a virtual environment:

Bash

# For Windows
python -m venv venv
venv\Scripts\activate

# For macOS/Linux
python3 -m venv venv
source venv/bin/activate
Install dependencies:
(First, ensure you have a requirements.txt file by running pip freeze > requirements.txt)

Bash

pip install -r requirements.txt
If you don't have the file, install manually:

Bash

pip install fastapi "uvicorn[standard]" google-generativeai python-dotenv PyPDF2 python-docx python-pptx requests beautifulsoup4 gTTS pydantic
Create an environment file:

Create a file named .env in the avatar-backend directory.

Add your Google Gemini API key to it:

GOOGLE_API_KEY="YOUR_API_KEY_HERE"
Run the backend server:

Bash

uvicorn main:app --reload
The server will be running at http://127.0.0.1:8000.

Frontend Setup (avatar-frontend)
Navigate to the frontend folder:

Bash

cd avatar-frontend
Install dependencies:

Bash

npm install
Add the Avatar Video:

Place your speaking avatar video file (e.g., avatar_speaking.mp4) inside the /public directory.

Ensure the filename matches the src attribute in the <video> tag in App.js.

Run the frontend server:

Bash

npm start
The application will open in your browser at http://localhost:3000.

How to Use
Choose an Input Method: Select either the "File" or "URL" tab on the left panel.

Provide Input: Upload a supported file (.pdf, .docx, .pptx) or paste a webpage URL.

Generate Summary: Click the "Generate Summary" button. The summary will appear in the left panel.

Listen to the Summary: In the right panel, select your desired language from the dropdown and click the "Speak" button. Use the "Pause" and "Resume" buttons to control playback.

Download: Click the download icon to save the summary as a .txt file.

Chat with the Avatar: Use the central panel to type questions about the document and get spoken responses from the avatar.eak" button. Use the Pause/Resume buttons as needed.
5.  **Chat with the Avatar:** Type a follow-up question about the document into the chat box in the center panel and click "Send". The avatar will provide a spoken response.
6.  **Download:** Click the download icon in the right panel to save the summary as a text file.
