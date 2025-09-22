This guide will walk you through setting up the chat application locally from scratch by cloning the repositories and configuring Docker Compose.

## 📋 Prerequisites

Before starting, ensure you have the following installed:
- **Git** - For cloning repositories
- **Docker** - For containerization
- **Docker Compose** - For orchestrating multiple containers
- **.NET 9 SDK** (optional, for manual development)
- **Node.js 18+** (optional, for manual development)

## 🚀 Step-by-Step Setup

### Step 1: Create Project Directory

```bash
# Create a main project directory
mkdir chatapp-project
cd chatapp-project
```

### Step 2: Clone Backend Repository

```bash
# Clone the backend (C# .NET) repository
git clone https://github.com/sepehrfazeli/chatapp.git chatApp

# Navigate to backend directory
cd chatApp
```

### Step 3: Clone Frontend Repository

```bash
# Go back to main project directory
cd ..

# Clone the frontend (React) repository
git clone https://github.com/sepehrfazeli/chatapp-frontend.git chatApp-frontend

# Navigate to frontend directory
cd chatApp-frontend
```

### Step 4: Create Docker Compose Configuration

Go back to the main project directory and create a `docker-compose.yml` file:

```bash
# Return to main project directory
cd ..

# Create docker-compose.yml file
touch docker-compose.yml
```

### Step 5: Docker Compose Configuration

Add the following content to your `docker-compose.yml` file:

```yaml
services:
  # Backend API
  chatapp-backend:
    build: 
      context: ./chatApp
      dockerfile: Dockerfile
    ports:
      - "5002:5002"
    networks:
      - chatapp-network

  # Frontend
  chatapp-frontend:
    build:
      context: ./chatApp-frontend  
      dockerfile: Dockerfile
    ports:
      - "5173:3000"
    depends_on:
      - chatapp-backend
    networks:
      - chatapp-network

networks:
  chatapp-network:
    driver: bridge

volumes:
  chatapp-data:
```

### Step 6: Launch the Application

```bash
# Build and start both frontend and backend
docker-compose up --build

# Or run in detached mode (background)
docker-compose up --build -d
```

## 🌐 Access the Application

Once the containers are running:

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5002
- **Health Check**: http://localhost:5002/health
