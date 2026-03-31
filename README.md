# 🚀 CodeLab - Online Code Compiler

A production-level online code compiler built with React, Node.js, and the Judge0 API. Execute C, Java, and Python code in your browser with a modern, professional interface.

## ✨ Features

- **Multi-Language Support**: Execute code in Python, Java, and C
- **Monaco Editor**: VS Code-like editor with syntax highlighting
- **Real-time Execution**: Powered by Judge0 API with instant feedback
- **Modern UI**: Dark theme with clean, minimal design
- **Responsive Layout**: Works seamlessly on desktop and mobile
- **Code Persistence**: Auto-saves code to localStorage
- **Keyboard Shortcuts**: Press Ctrl+Enter to run code
- **Theme Toggle**: Switch between dark and light modes
- **Copy Output**: Easily copy execution results
- **Error Handling**: Comprehensive error messages and status indicators

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI framework
- **Tailwind CSS** - Styling
- **Monaco Editor** - Code editor with VS Code experience
- **Axios** - HTTP client

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Judge0 API** - Code execution engine
- **Axios** - HTTP client for Judge0 integration

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v14 or higher)
- npm or yarn
- A Judge0 API key from RapidAPI (see Setup section)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd online-code-compiler
```

### 2. Get Judge0 API Key

1. Visit [RapidAPI](https://rapidapi.com/judge0-official/api/judge0-ce)
2. Sign up or log in
3. Subscribe to the Judge0 CE API (free tier available)
4. Copy your API key

### 3. Set Up Environment Variables

Copy the example environment file and update it with your API key:

**For Server:**
```bash
cd server
cp .env.example .env
```

Edit `.env` and add your Judge0 API key:
```env
JUDGE0_API_URL=https://judge0-ce.p.rapidapi.com
JUDGE0_API_KEY=your_actual_rapidapi_key_here
PORT=5000
NODE_ENV=development
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=10
```

### 4. Install Dependencies

Install all dependencies at once:
```bash
npm run install:all
```

Or install separately:
```bash
# Install root dependencies
npm install

# Install client dependencies
cd client
npm install
cd ..

# Install server dependencies
cd server
npm install
cd ..
```

### 5. Run the Application

Start both frontend and backend concurrently:
```bash
npm start
```

Or run separately in different terminals:

**Terminal 1 - Backend:**
```bash
cd server
npm start
```

**Terminal 2 - Frontend:**
```bash
cd client
npm start
```

The application will be available at:
- Frontend: `http://localhost:3000`
- Backend: `http://localhost:5000`

## 📁 Project Structure

```
online-code-compiler/
├── client/                 # React frontend
│   ├── public/            # Static assets
│   ├── src/
│   │   ├── components/    # React components
│   │   │   ├── Editor.jsx
│   │   │   ├── OutputConsole.jsx
│   │   │   ├── LanguageSelector.jsx
│   │   │   └── Navbar.jsx
│   │   ├── pages/         # Page components
│   │   │   └── Home.jsx
│   │   ├── utils/         # Utility functions
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── index.js
│   │   └── index.css
│   ├── package.json
│   └── tailwind.config.js
├── server/                # Node.js backend
│   ├── routes/            # API routes
│   │   └── runCode.js
│   ├── services/          # Business logic
│   │   └── judge0Service.js
│   ├── middleware/        # Express middleware
│   │   └── validation.js
│   ├── index.js           # Server entry point
│   ├── .env.example
│   └── package.json
├── package.json           # Root package.json
├── .env.example           # Environment variables template
└── README.md
```

## 🎯 Usage

### Running Code

1. Select your programming language from the dropdown
2. Write or paste your code in the editor
3. Click "Run Code" or press `Ctrl + Enter`
4. View the output in the console panel

### Features

- **Language Selection**: Choose between Python, Java, and C
- **Code Editor**: Write code with syntax highlighting and auto-completion
- **Output Console**: View execution results, errors, and status
- **Clear Editor**: Reset the editor and console
- **Copy Output**: Copy execution results to clipboard
- **Theme Toggle**: Switch between dark and light modes
- **Code Persistence**: Your code is automatically saved

## 🔧 Configuration

### Server Configuration

Configure the server by editing `server/.env`:

```env
# Judge0 API
JUDGE0_API_URL=https://judge0-ce.p.rapidapi.com
JUDGE0_API_KEY=your_rapidapi_key_here

# Server
PORT=5000
NODE_ENV=development

# Rate Limiting
RATE_LIMIT_WINDOW_MS=60000  # 1 minute
RATE_LIMIT_MAX_REQUESTS=10  # Max 10 requests per minute
```

### Client Configuration

Configure the client by editing `client/.env`:

```env
REACT_APP_API_URL=http://localhost:5000
```

## 🌐 API Endpoints

### POST /api/run

Execute code and return results.

**Request:**
```json
{
  "language": "python",
  "code": "print('Hello, World!')",
  "input": ""
}
```

**Response:**
```json
{
  "success": true,
  "output": "Hello, World!\n",
  "error": "",
  "status": "Accepted",
  "executionTime": 0.5,
  "memory": 1024,
  "language": "python"
}
```

### GET /api/health

Check server health status.

**Response:**
```json
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

## 🔐 Security

- **Rate Limiting**: Prevents abuse with configurable rate limits
- **Input Validation**: Validates all code submissions before execution
- **Size Limits**: Restricts code size to prevent resource exhaustion
- **Error Handling**: Comprehensive error handling prevents information leakage

## 🐛 Troubleshooting

### "Failed to submit code for execution"
- Verify your Judge0 API key is correct
- Check your RapidAPI subscription status
- Ensure your internet connection is stable

### "Server not reachable"
- Verify the backend server is running on port 5000
- Check the API URL in `client/.env`
- Ensure no firewall is blocking the connection

### "Too many requests"
- Wait for the rate limit window to expire (default: 1 minute)
- Adjust `RATE_LIMIT_MAX_REQUESTS` in `server/.env`

### Editor not loading
- Clear your browser cache
- Check browser console for errors
- Verify Monaco Editor dependencies are installed

## 📝 Development

### Adding New Languages

To add support for more languages:

1. Update `server/middleware/validation.js` with new language IDs
2. Add the language to the client's `LanguageSelector.jsx`
3. Add default code snippets in `Editor.jsx`

### Customizing the Theme

Modify `client/tailwind.config.js` and `client/src/index.css` to customize colors and styling.

## 🚀 Deployment

### Backend Deployment

Deploy the backend to platforms like:
- Heroku
- AWS Lambda
- Google Cloud Functions
- DigitalOcean App Platform

### Frontend Deployment

Deploy the frontend to platforms like:
- Vercel
- Netlify
- GitHub Pages
- AWS Amplify

**Build for Production:**
```bash
cd client
npm run build
```

The build output will be in `client/build/`.

## 📄 License

This project is licensed under the MIT License.

## 👨‍💻 Author

Built as a portfolio project demonstrating full-stack development skills and system design.

## 🙏 Acknowledgments

- Judge0 API for providing the code execution engine
- Monaco Editor for the excellent code editing experience
- React and Tailwind CSS for the modern UI framework

## 📞 Support

For issues, questions, or contributions, please open an issue on GitHub or contact the project maintainer.

---

**Note**: This project uses the Judge0 API's free tier, which has usage limits. For production use, consider upgrading to a paid plan or implementing your own code execution sandbox.
