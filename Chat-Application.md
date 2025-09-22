# Chat Application

A real-time chat application built with .NET 9, React, and SignalR.

## 🚀 **Live Demo**
- **Frontend**: https://sepehr-chatapp-frontend.happyforest-d52b3acf.westeurope.azurecontainerapps.io
- **Backend**: https://sepehr-chatapp-backend.happyforest-d52b3acf.westeurope.azurecontainerapps.io

> **Note**: The Azure URLs have been restricted to my IP address using ingress rules for security reasons. If you want to test the live demo, please let me know your IP address.

## 🛠️ **Local Development Setup**

### **Prerequisites**
- .NET 9 SDK
- Node.js 18+
- Docker (optional)
- Docker Compose (optional)

### **Method 1: Docker Compose (Easiest)**

```bash
# Start both frontend and backend
docker-compose up --build

# Access the application
# Frontend: http://localhost:5173
# Backend: http://localhost:5002
```

### **Method 2: Individual Docker Containers**

**Backend:**
```bash
# Build backend image
cd chatApp
docker build -t chatapp-backend .

# Run backend container
docker run -p 5002:5002 chatapp-backend
```

**Frontend:**
```bash
# Build frontend image  
cd chatApp-frontend
docker build -t chatapp-frontend .

# Run frontend container
docker run -p 5173:3000 chatapp-frontend
```

### **Method 3: Manual Development Mode**

**Backend:**
```bash
# Navigate to backend directory
cd chatApp

# Restore dependencies
dotnet restore

# Run the application
dotnet run

# Backend will be available at: http://localhost:5002
```

**Frontend:**
```bash
# Navigate to frontend directory
cd chatApp-frontend

# Install dependencies
npm install

# Start development server
npm run dev

# Frontend will be available at: http://localhost:5173
```

## 📊 **Features**

### **Core Features**
- ✅ **Single Chat Room** - All users share the same conversation space
- ✅ **User Input Validation** - Users must enter their name and message before sending
- ✅ **Message Display** 
  - Shows each message with the sender's name
  - Visually distinguishes between your messages and others' messages
  - Different colored chat bubbles for user identification
- ✅ **Real-time Updates** - New messages appear instantly without page refresh using SignalR

### **Technical Implementation**
- ✅ **C# Backend** - Built with .NET 9 and ASP.NET Core
- ✅ **React Frontend** - Modern React application with Vite
- ✅ **WebSocket Communication** - Real-time messaging using SignalR (Microsoft's WebSocket implementation)

### **Bonus Features**
- ✅ **Message Persistence** - Messages are saved to SQLite database and persist across sessions
- ✅ **Message Timestamps** - Each message displays the time it was sent
- ✅ **Auto-scroll to Latest Message** - Chat automatically scrolls to show new messages
- ✅ **Input Validation** 
  - Prevents empty messages
  - Character limits for names (2-20 characters) and messages (1-500 characters)
  - Real-time validation feedback
- ✅ **Dynamic Name Updates** - When users change their name, all their previous messages update automatically

## 📁 **Project Structure**

```
├── chatApp/                 # .NET Backend
│   ├── Data/               # Entity Framework context
│   ├── Hubs/               # SignalR hubs
│   ├── Models/             # Data models
│   └── Program.cs          # Application entry point
├── chatApp-frontend/        # React Frontend
│   ├── src/
│   │   └── App.jsx         # Main React component
│   └── package.json
├── docker-compose.yml       # Docker Compose configuration
└── README.md
```