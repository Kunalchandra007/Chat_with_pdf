# 📄 Chat With PDF

A futuristic AI-powered web application that allows users to upload PDF documents and interact with them through natural language conversations. Built with React, Flask, and Google's Gemini AI.

![Chat With PDF](https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react)
![Flask](https://img.shields.io/badge/Flask-3.1.2-000000?style=for-the-badge&logo=flask)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-8B5CF6?style=for-the-badge&logo=google)

## ✨ Features

- 🚀 **Modern UI/UX** - Futuristic design with smooth animations and glassmorphism effects
- 📤 **PDF Upload** - Drag and drop or click to upload PDF documents
- 💬 **AI-Powered Chat** - Ask questions about your PDF content using Google's Gemini AI
- 🔍 **Semantic Search** - Uses FAISS vector store for efficient document retrieval
- 📱 **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- ⚡ **Real-time Processing** - Fast PDF processing and instant responses
- 🎨 **Beautiful Animations** - Smooth transitions and interactive elements

## 🛠️ Tech Stack

### Frontend
- **React** 18.3.1
- **React Router** 6.24.0
- **React Bootstrap** 2.10.4
- **Axios** 1.7.2
- **React Toastify** 10.0.5
- **FontAwesome** Icons

### Backend
- **Flask** 3.1.2
- **Flask-CORS** 6.0.1
- **LangChain** 1.1.2
- **Google Generative AI** 0.8.5
- **FAISS** (CPU) 1.13.1
- **PyPDF2** 3.0.1
- **Python-dotenv** 1.2.1

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Python** 3.12 or higher
- **Node.js** 16.x or higher
- **npm** or **yarn**
- **Google API Key** for Gemini AI

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Kunalchandra007/Chat_with_pdf.git
cd Chat_with_pdf
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
.\venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
echo GOOGLE_API_KEY=your_google_api_key_here > .env
```

**Important:** Get your Google API key from [Google AI Studio](https://makersuite.google.com/app/apikey)

### 3. Frontend Setup

```bash
# Navigate to frontend directory
cd ../frontend

# Install dependencies
npm install
```

## 🎯 Running the Application

### Start Backend Server

```bash
cd backend
.\venv\Scripts\activate  # On Windows
python index.py
```

Backend will run on: `http://localhost:5000`

### Start Frontend Server

```bash
cd frontend
npm start
```

Frontend will run on: `http://localhost:3000`

## 📖 Usage

1. **Navigate to Home Page** - Visit `http://localhost:3000`
2. **Go to Chat Bot** - Click "Get Started" or navigate to `/Bot`
3. **Upload PDF** - Drag and drop or click to upload your PDF file
4. **Ask Questions** - Type your question in the input field
5. **Get Answers** - The AI will analyze the PDF and provide relevant answers

## 🎨 Features Walkthrough

### Home Page
- Hero section with animated gradient text
- Timeline showing how to use the application
- Smooth scroll animations

### Chat Bot Page
- Futuristic file uploader with drag-and-drop
- Real-time question answering
- Conversation history display
- Loading animations

### FAQ Page
- Accordion-style frequently asked questions
- Smooth expand/collapse animations

### Authentication Pages
- Login and Register forms
- Form validation with toast notifications
- Glassmorphic design

## 🔧 Configuration

### Backend Configuration

Edit `backend/index.py` to customize:
- Port number (default: 5000)
- CORS settings
- Model parameters (temperature, chunk size, etc.)

### Frontend Configuration

Edit `frontend/src/Pages/ChatBot/Chatbot.jsx` to customize:
- API endpoint URL
- File upload settings
- UI components

## 📁 Project Structure

```
Chat_with_pdf/
├── backend/
│   ├── venv/                 # Virtual environment
│   ├── index.py              # Flask application
│   ├── requirements.txt      # Python dependencies
│   ├── .env                  # Environment variables
│   └── faiss_index/          # Generated FAISS index
├── frontend/
│   ├── public/               # Static files
│   ├── src/
│   │   ├── Components/       # Reusable components
│   │   ├── Pages/            # Page components
│   │   │   ├── Home/
│   │   │   ├── ChatBot/
│   │   │   ├── About/
│   │   │   ├── Login/
│   │   │   ├── RegisterForm/
│   │   │   ├── Timeline/
│   │   │   ├── Footer/
│   │   │   └── Spinner/
│   │   ├── App.js            # Main app component
│   │   ├── App.css           # Global styles
│   │   └── index.js          # Entry point
│   ├── package.json          # Node dependencies
│   └── README.md
├── .gitignore
└── README.md
```

## 🔐 Environment Variables

Create a `.env` file in the `backend` directory:

```env
GOOGLE_API_KEY=your_google_api_key_here
```

## 🐛 Troubleshooting

### Backend Issues

**Module not found errors:**
```bash
pip install -r requirements.txt --upgrade
```

**FAISS index errors:**
- Delete the `faiss_index` folder and upload PDF again

**API key errors:**
- Verify your Google API key in `.env` file
- Check if the key has proper permissions

### Frontend Issues

**Dependencies errors:**
```bash
rm -rf node_modules package-lock.json
npm install
```

**CORS errors:**
- Ensure backend is running on port 5000
- Check CORS configuration in `backend/index.py`

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Kunal**

- GitHub: [@Kunalchandra007](https://github.com/Kunalchandra007)
- Project Link: [https://github.com/Kunalchandra007/Chat_with_pdf](https://github.com/Kunalchandra007/Chat_with_pdf)

## 🙏 Acknowledgments

- Google Gemini AI for powerful language model
- LangChain for document processing framework
- FAISS for efficient similarity search
- React community for amazing tools and libraries

## 📸 Screenshots

### Home Page
Modern landing page with futuristic design and smooth animations.

### Chat Interface
Interactive chat interface with PDF upload and real-time responses.

### FAQ Section
Comprehensive FAQ with accordion-style questions and answers.

---

⭐ If you found this project helpful, please give it a star!

Made with ❤️ by Kunal
