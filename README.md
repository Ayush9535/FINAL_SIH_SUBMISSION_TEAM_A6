# SIH-CATTLE-BREED-RECOGNITION

A comprehensive AI-powered cattle and buffalo breed recognition system built as part of the Smart India Hackathon. This project enables farmers and agricultural workers to identify cattle and buffalo breeds using mobile app image recognition, supported by a robust backend and admin dashboard.

---

## 📋 Project Overview

**Cattle Breed Recognition System** is an innovative solution that helps identify cattle and buffalo breeds from images. The system features:

- **Mobile Application**: A cross-platform mobile app (iOS, Android, Web) built with React Native and Expo for on-field breed identification
- **AI/ML Model**: TensorFlow Lite models for real-time image classification of cattle and buffalo breeds
- **Multi-language Support**: Comprehensive translations for Indian languages including Hindi, Gujarati, Bengali, Tamil, Kannada, Telugu, and more
- **Backend Server**: Node.js/Express server for authentication, user management, and data analytics
- **Admin Dashboard**: Web-based dashboard for managing datasets, registrations, and analytics
- **Security**: JWT-based authentication for secure data handling

### Key Features:
- Real-time breed identification using on-device ML models
- User registration and authentication
- Breed information and guidance
- Chat bot support (multilingual)
- History tracking of identified breeds
- Admin dashboard for data management
- Analytics and reporting
- Offline functionality

---

## 🛠️ Tech Stack

### **Frontend (Mobile App) - `cattle-breed-app/`**
- **Framework**: React Native with Expo
- **Language**: TypeScript
- **Navigation**: Expo Router (File-based routing)
- **State Management**: React Context API
- **Internationalization**: i18next, react-i18next
- **UI Components**: Custom themed components with React Native UI
- **Camera**: expo-camera, expo-image-picker
- **Storage**: React Native AsyncStorage, Expo SQLite
- **HTTP Client**: Axios
- **Icons**: Expo Vector Icons

### **Mobile ML**
- **Models**: TensorFlow Lite (.tflite)
- **On-device Inference**: Neural network quantized models for cattle/buffalo breed recognition

### **Backend Server - `Server/`**
- **Runtime**: Node.js
- **Framework**: Express.js
- **Language**: JavaScript
- **Database**: PostgreSQL
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: Bcrypt
- **File Management**: ImageKit, Archiver
- **Email**: SMTP integration
- **Validation**: express-validator
- **Development**: Nodemon (hot-reload)

### **Web Dashboard - `web-dashboard/`**
- **Framework**: React 19
- **Language**: JavaScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **UI Components**: Lucide React Icons
- **Routing**: React Router DOM
- **Charts**: Recharts
- **HTTP Client**: Axios
- **Deployment**: Vercel

### **Infrastructure & Tools**
- **Version Control**: Git
- **Package Manager**: npm
- **Linting**: ESLint
- **Containerization**: Docker-ready
- **CI/CD**: EAS (Expo Application Services)

---

## 📁 Folder Structure

```
SIH-CATTLE-BREED-RECOGNITION/
├── cattle-breed-app/                # Mobile App (React Native + Expo)
│   ├── app/                         # Expo Router screens
│   │   ├── (tabs)/                  # Tab-based navigation
│   │   │   ├── index.tsx            # Home/Identification screen
│   │   │   ├── upload.tsx           # Image upload screen
│   │   │   ├── history.tsx          # Breed history
│   │   │   ├── chatbot.tsx          # AI Chatbot
│   │   │   ├── settings.tsx         # App settings
│   │   ├── login.tsx                # Login screen
│   │   ├── register.tsx             # Registration screen
│   │   └── registration-detail.tsx  # Registration details
│   ├── assets/                      # Static assets & ML Models
│   │   ├── models/                  # TensorFlow Lite models
│   │   │   ├── cattle_buffalo_effb3_FP32.tflite
│   │   │   ├── efficientnetb3_cattle_fp32.tflite
│   │   │   └── buffalo_fp32.tflite
│   │   ├── cattle/                  # Cattle breed metadata (JSON)
│   │   │   ├── gir.json
│   │   │   ├── kankrej.json
│   │   │   ├── red_sindhi.json
│   │   │   ├── sahiwal.json
│   │   │   └── tharparkar.json
│   │   ├── buffalo/                 # Buffalo breed metadata (JSON)
│   │   │   ├── jaffarabadi.json
│   │   │   ├── murrah.json
│   │   │   ├── nili_ravi.json
│   │   │   ├── pandharpuri.json
│   │   │   └── surti.json
│   │   └── images/                  # UI images and icons
│   ├── components/                  # Reusable React components
│   │   ├── ui/                      # UI components library
│   │   └── CustomTabBar.tsx         # Custom navigation bar
│   ├── src/
│   │   ├── components/              # App-specific components
│   │   ├── contexts/                # React Context providers
│   │   │   ├── AuthContext.tsx
│   │   │   ├── LanguageContext.tsx
│   │   │   └── NetworkContext.tsx
│   │   ├── hooks/                   # Custom React hooks
│   │   ├── i18n/                    # Internationalization scripts & translations
│   │   ├── services/                # API services, ML inference
│   │   └── utils/                   # Utility functions
│   ├── backend/                     # ML model conversion scripts
│   ├── __tests__/                   # Test suites
│   ├── constants/                   # App constants & theme
│   └── package.json
│
├── Server/                          # Backend API Server
│   ├── src/
│   │   ├── server.js                # Express server entry point
│   │   ├── config/
│   │   │   └── database.js          # PostgreSQL connection config
│   │   ├── controllers/             # Route handlers
│   │   │   ├── authController.js    # Authentication logic
│   │   │   ├── registrationController.js
│   │   │   ├── analyticsController.js
│   │   │   ├── datasetController.js
│   │   │   ├── historyController.js
│   │   │   └── workerController.js
│   │   ├── routes/                  # API route definitions
│   │   │   ├── authRoutes.js
│   │   │   ├── registrationRoutes.js
│   │   │   ├── analyticsRoutes.js
│   │   │   └── datasetRoutes.js
│   │   ├── middleware/              # Express middleware
│   │   │   ├── auth.js              # JWT verification
│   │   │   └── errorHandler.js      # Error handling
│   │   ├── scripts/                 # Database utilities
│   │   │   ├── initDatabase.js      # DB initialization
│   │   │   └── updateSchema.js      # Schema updates
│   │   └── public/                  # Static files & datasets
│   ├── package.json
│   └── .env                         # Environment variables
│
├── web-dashboard/                   # Admin Dashboard (React)
│   ├── src/
│   │   ├── pages/                   # Dashboard pages
│   │   │   ├── AdminLogin.jsx
│   │   │   ├── Dashboard.jsx        # Main admin panel
│   │   │   └── Analytics.jsx        # Analytics & reporting
│   │   ├── components/              # Reusable components
│   │   │   ├── RegistrationsList.jsx
│   │   │   ├── ApprovedSamples.jsx
│   │   │   ├── RejectedSamples.jsx
│   │   │   ├── PendingEvaluations.jsx
│   │   │   ├── analytics/           # Analytics visualizations
│   │   │   │   ├── DistributionChart.jsx
│   │   │   │   ├── GrowthTrendChart.jsx
│   │   │   │   └── StatsCard.jsx
│   │   │   └── RegisterFlw.jsx      # FLW registration
│   │   ├── services/
│   │   │   └── AnalyticsService.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/                      # Static assets
│   ├── package.json
│   └── vite.config.js
│
└── README.md                        # This file
```

---

## 🚀 How to Run Locally

### Prerequisites

Ensure you have the following installed on your system:
- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **Git**
- **PostgreSQL** (for backend database)
- **Expo CLI** (for mobile app): `npm install -g expo-cli`

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Ayush9535/SIH-CATTLE-BREED-RECOGNITION.git
cd SIH-CATTLE-BREED-RECOGNITION
```

### 2️⃣ Setup Backend Server

```bash
cd Server

# Install dependencies
npm install

# Create .env file with the following variables
# .env
# DATABASE_URL=postgresql://user:password@localhost:5432/cattle_breed_db
# JWT_SECRET=your_jwt_secret_here
# PORT=5000

# Initialize the database
npm run init-db

# Start the server
npm run dev
```

The backend server will run on `http://localhost:5000`

### 3️⃣ Setup Mobile App

```bash
cd cattle-breed-app

# Install dependencies
npm install

# Create .env file with API endpoints
# .env
# EXPO_PUBLIC_API_URL=http://localhost:5000

# Start the Expo development server
npm start

# For Android emulator
npm run android

# For iOS simulator
npm run ios

# For Web
npm run web
```

### 4️⃣ Setup Web Dashboard

```bash
cd web-dashboard

# Install dependencies
npm install

# Create .env file if needed
# .env
# VITE_API_URL=http://localhost:5000

# Start development server
npm run dev

# Build for production
npm run build
```

The web dashboard will run on `http://localhost:5173`

### 5️⃣ Database Setup (PostgreSQL)

```bash
# Connect to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE cattle_breed_db;

# Run initialization script from Server folder
cd Server
npm run init-db
```

---

## 📱 Available Scripts

### Mobile App (`cattle-breed-app/`)
```bash
npm start          # Start Expo development server
npm run android    # Run on Android emulator
npm run ios        # Run on iOS simulator
```

### Backend Server (`Server/`)
```bash
npm start          # Start production server
npm run dev        # Start with hot-reload (nodemon)
npm run init-db    # Initialize database
```

### Web Dashboard (`web-dashboard/`)
```bash
npm run dev        # Start development server
npm run build      # Build for production
```

---

## 🔐 Environment Variables

### Backend (`Server/.env`)
```env
DATABASE_URL=postgresql://user:password@localhost:5432/cattle_breed_db
JWT_SECRET=your_super_secret_jwt_key_here
PORT=5000
NODE_ENV=development
```

### Mobile App (`cattle-breed-app/.env`)
```env
EXPO_PUBLIC_API_URL=http://localhost:5000
```

### Web Dashboard (`web-dashboard/.env`)
```env
VITE_API_URL=http://localhost:5000
```

---

**Repository**: [SIH-CATTLE-BREED-RECOGNITION](https://github.com/Ayush9535/SIH-CATTLE-BREED-RECOGNITION)
