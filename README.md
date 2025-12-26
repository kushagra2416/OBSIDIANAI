# 🤖 OBSIDIANAI - Conversational Image Recognition Chatbot

[![License: MIT](https://img.shields.io/badge/License-MIT-lime.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115.0-009688.svg)](https://fastapi.tiangolo.com/)
[![Gemini](https://img.shields.io/badge/Google-Gemini%202.5%20Flash-4285F4.svg)](https://ai.google.dev/)

A powerful full-stack web application for conversational image recognition powered by Google Gemini API. Features a sleek dark interface with lime green accents, user authentication, persistent chat history, and intelligent image analysis.

## ✨ Features

- 🔐 **User Authentication**: Secure login and registration with email verification
- 💬 **Chat Management**: Create, search, delete, and archive conversations
- 🖼️ **Image Recognition**: Upload images and get AI-powered descriptions and analysis
- 📝 **PDF Support**: Upload and analyze PDF documents
- 🧠 **User Memory**: Personalized AI responses based on user preferences
- 🔄 **Conversation History**: Maintains context for intelligent follow-up questions
- 🤖 **Gemini Integration**: Powered by Google Gemini 2.5 Flash model
- 📋 **Markdown Support**: Beautiful formatted responses with code highlighting
- 🎨 **Minimalist UI**: Clean dark design with lime green (#00ff00) accents

## 📸 Screenshots

### Login Interface
![Login Interface](screenshots/login.png)

### Chat Interface
![Chat Interface](screenshots/chat.png)

### Image Upload & Analysis
![Image Upload Demo](screenshots/image_upload.png)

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

## 🛠️ Technologies Used

- **Backend**: Python, FastAPI, SQLAlchemy, SQLite, python-dotenv, Werkzeug
- **Frontend**: HTML, CSS, JavaScript, Marked.js (for Markdown rendering)
- **AI**: Google Gemini 2.5 Flash API
- **Database**: SQLite

## 📡 API Endpoints

### Authentication
- `POST /api/register` - Register new user
- `POST /api/login` - User login
- `POST /api/logout` - User logout
- `GET /api/check-auth` - Check authentication status
- `POST /api/send-verification-code` - Send email verification code
- `POST /api/verify-email-code` - Verify email code
- `POST /api/reset-password` - Reset password (authenticated)
- `POST /api/forgot-password-reset` - Reset password (forgot password flow)

### Chat Management
- `POST /api/chats` - Create new chat
- `GET /api/chats` - Get all chats (supports search and archive filters)
- `GET /api/chats/{chat_id}` - Get specific chat with messages
- `DELETE /api/chats/{chat_id}` - Delete chat
- `POST /api/chats/{chat_id}/archive` - Archive chat
- `PUT /api/chats/{chat_id}/title` - Update chat title
- `POST /api/chats/{chat_id}/messages` - Send message to chat

### User Features
- `GET /api/user-memory` - Get user memory/preferences
- `PUT /api/user-memory` - Update user memory/preferences
- `POST /api/upload-image` - Upload image or PDF file

## Notes

- The database file (`chatbot.db`) will be created automatically on first run
- Images are stored as base64-encoded strings in the database
- Session-based authentication is used
- All API requests require authentication (except register/login)

## ❓ Troubleshooting

### Common Issues

1. **CORS Errors**
   - Ensure the backend is running on `http://localhost:5000`
   - Make sure the frontend is accessing the correct URL
   - Check that both servers are running

2. **Database Errors**
   - Delete `backend/chatbot.db` and restart the server to reset the database
   - Check file permissions on the database file

3. **Missing .env file**
   - Create `.env` file in the `backend` directory
   - Copy contents from `.env.example`
   - Add your Gemini API key

4. **Gemini API Errors**
   - Verify your API key is correct at https://aistudio.google.com/
   - Check your API quota and rate limits
   - Ensure you have internet connectivity

5. **Image Upload Issues**
   - Verify the `backend/uploads` directory exists
   - Check file size limits (default: reasonable sizes for web)
   - Supported formats: JPEG, PNG, GIF, PDF

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Google Gemini API for powerful AI capabilities
- FastAPI for the excellent web framework
- The open-source community for various libraries and tools

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

**Made with ❤️ using Google Gemini AI**

