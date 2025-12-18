# Conversational Image Recognition Chatbot

A full-stack web application for conversational image recognition using Google Gemini API. Features user authentication, chat history management, and a minimalist UI with lime green accents.

## Features

- **User Authentication**: Login and registration system
- **Chat Management**: Create, search, delete, and archive chats
- **Image Recognition**: Upload images and get AI-powered descriptions
- **Conversation History**: Maintains context for follow-up questions
- **Gemini Integration**: Uses Google Gemini 2.5 Flash model
- **Markdown Support**: Responses are formatted in clean Markdown
- **Minimalist UI**: Clean design with lime green color scheme

## Project Structure

```
.
├── backend/
│   ├── app.py              # Flask backend API
│   ├── requirements.txt    # Python dependencies
│   ├── .env                # Environment variables (create this file)
│   └── chatbot.db         # SQLite database (created automatically)
├── frontend/
│   ├── index.html         # Login/Registration page
│   ├── home.html          # Main chat interface
│   ├── styles.css         # Styling
│   ├── auth.js            # Authentication logic
│   └── home.js            # Chat interface logic
└── README.md
```

## Setup Instructions

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
```

3. Activate the virtual environment:
- Windows:
```bash
venv\Scripts\activate
```
- Linux/Mac:
```bash
source venv/bin/activate
```

4. Install dependencies:
```bash
pip install -r requirements.txt
```

5. Create a `.env` file in the `backend` directory:
```bash
# Copy the example file and edit it
cp .env.example .env
```

   Then edit the `.env` file with your actual values:
   ```
   GEMINI_API_KEY=your_gemini_api_key_here
   EMAIL_USERNAME=your_email@example.com
   EMAIL_PASSWORD=your_app_password_here
   ```
   
   Get your Gemini API key from: https://aistudio.google.com/

6. Run the Flask server:
```bash
python app.py
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Open the `frontend` folder in your file system
2. Open `index.html` in a web browser (or use a local server)

**Note**: For best results, use a local web server. You can use Python's built-in server:

```bash
cd frontend
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Usage

1. **Register/Login**: Create an account or login with existing credentials
2. **Create a Chat**: Click "New Chat" in the sidebar
4. **Upload Images**: Click the camera icon to upload an image
5. **Ask Questions**: Type your question and press Enter or click Send
6. **Manage Chats**: 
   - Search chats using the search button
   - Delete or archive chats using the three-dot menu (⋯) in the chat header

## Technologies Used

- **Backend**: Python, Flask, SQLAlchemy, SQLite, python-dotenv
- **Frontend**: HTML, CSS, JavaScript, Marked.js (for Markdown rendering)
- **Database**: SQLite

## Notes

- The database file (`chatbot.db`) will be created automatically on first run
- Images are stored as base64-encoded strings in the database
- Session-based authentication is used
- All API requests require authentication (except register/login)

## Troubleshooting

1. **CORS Errors**: Make sure the backend is running and the frontend is accessing it from the correct URL
2. **Database Errors**: Delete `chatbot.db` and restart the server to reset the database
3. **Missing .env file**: Make sure you've created the `.env` file in the `backend` directory.

