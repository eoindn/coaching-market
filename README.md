# CoachConnect - Coaching Marketplace Platform

A full-stack web application connecting coaches with clients. Built with React (Vite) frontend and Express/MongoDB backend, featuring Firebase authentication.

## 🚀 Project Overview

CoachConnect is a marketplace platform where:
- **Coaches** can create profiles showcasing their expertise and services
- **Clients** can browse and connect with coaches
- **Companies** can find coaching solutions for their teams

## 🛠️ Tech Stack

### Frontend
- **React 19** - UI framework
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **React Router** - Navigation
- **Firebase Auth** - User authentication
- **Three.js & React Three Fiber** - 3D graphics
- **Framer Motion** - Animations

### Backend
- **Express.js** - Web server
- **MongoDB (Atlas)** - Database
- **Mongoose** - ODM for MongoDB
- **Firebase Admin** - Server-side auth verification

## 📋 Prerequisites

Before you begin, ensure you have:
- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **MongoDB Atlas** account (free tier works)
- **Firebase** project with Authentication enabled

## 🔧 Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd coaching-market
```

### 2. Frontend Setup

```bash
cd client
npm install
```

Create a `.env` file in the `client/` directory:

```bash
# Copy the example file
cp .env.example .env
```

Edit `.env` and add your Firebase configuration:

```env
VITE_FIREBASE_API_KEY=your_api_key_here
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789012
VITE_FIREBASE_APP_ID=1:123456789012:web:xxxxxxxxxxxxx
VITE_FIREBASE_MEASUREMENT_ID=G-XXXXXXXXXX
VITE_API_URL=http://localhost:5000
```

**Where to find Firebase config:**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project
3. Click ⚙️ → Project Settings
4. Scroll to "Your apps" → Select your web app
5. Copy the `firebaseConfig` values

### 3. Backend Setup

```bash
cd client/profile-backend
npm install
```

Create a `.env` file in the `client/profile-backend/` directory:

```bash
# Copy the example file
cp .env.example .env
```

Edit `.env` and add your MongoDB connection string:

```env
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.xxxxx.mongodb.net/?retryWrites=true&w=majority
```

**Where to find MongoDB URI:**
1. Go to [MongoDB Atlas](https://cloud.mongodb.com/)
2. Click "Connect" on your cluster
3. Choose "Connect your application"
4. Copy the connection string
5. Replace `<username>` and `<password>` with your database user credentials

### 4. Firebase Authentication Setup

1. In Firebase Console, enable **Authentication**
2. Enable sign-in methods you want (Email/Password recommended)
3. Add your domain to authorized domains in Authentication settings

## 🏃 Running the Application

You need to run **both** the frontend and backend servers:

### Terminal 1: Start the Backend

```bash
cd client/profile-backend
npm start
```

The backend will run on `http://localhost:5000`

### Terminal 2: Start the Frontend

```bash
cd client
npm run dev
```

The frontend will run on `http://localhost:5173` (or similar - Vite will show the URL)

## 📁 Project Structure

```
coaching-market/
├── client/                      # Frontend application
│   ├── src/
│   │   ├── assets/             # Images, icons, etc.
│   │   ├── components/         # Reusable React components
│   │   ├── contexts/           # React contexts (auth, etc.)
│   │   ├── firebase/           # Firebase configuration & helpers
│   │   ├── models/             # Data models
│   │   ├── pages/              # Page components
│   │   │   ├── LandingPage.jsx
│   │   │   ├── SignUp.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── CoachProfile.jsx
│   │   │   ├── ClientProfile.jsx
│   │   │   ├── CoachDashboard.jsx
│   │   │   ├── ClientDashboard.jsx
│   │   │   └── UpdatePage.jsx
│   │   └── utils/              # Utility functions
│   ├── public/                 # Static assets
│   ├── package.json
│   └── vite.config.js
│
└── client/profile-backend/     # Backend API
    ├── config/                 # Configuration files
    ├── lib/                    # MongoDB connection
    ├── server.js               # Main server file
    └── package.json
```

## 🔑 Key Features

- **User Authentication** - Firebase-based signup/login
- **Role-based Access** - Different dashboards for coaches and clients
- **Profile Management** - Create and update coach/client profiles
- **Responsive Design** - Mobile-friendly interface
- **3D Graphics** - Interactive visual elements

## 🌐 Available Routes

### Frontend Routes
- `/` - Landing page
- `/signup` - User registration
- `/login` - User login
- `/profile/coach` - Coach profile view
- `/profile/client` - Client profile view
- `/profile/account` - Account settings
- `/dashboard/coach` - Coach dashboard
- `/dashboard/client` - Client dashboard
- `/profile/update` - Update profile information

### Backend API Endpoints
- `GET /api/health` - Health check
- `POST /api/profile/onboarding` - Create new profile
- `PUT /api/profile` - Update existing profile
- `GET /api/profile/:id` - Get profile by ID

## 🐛 Troubleshooting

### Frontend won't start
- Make sure you've created `client/src/firebase/firebase.js` (it's in `.gitignore`)
- Check that all Firebase config values are correct in `.env`
- Run `npm install` in the `client/` directory

### Backend won't start
- Verify MongoDB connection string is correct
- Make sure MongoDB Atlas cluster is running
- Check that your IP is whitelisted in MongoDB Atlas Network Access
- Run `npm install` in the `client/profile-backend/` directory

### Authentication not working
- Verify Firebase Authentication is enabled in Firebase Console
- Check that you've enabled the sign-in methods you're using
- Make sure the domain is authorized in Firebase settings

### Can't connect to backend
- Ensure backend is running on port 5000
- Check that `VITE_API_URL` in frontend `.env` matches backend URL
- Verify no firewall is blocking the connection

## 📝 Development Notes

### Building for Production

**Frontend:**
```bash
cd client
npm run build
```

This creates a `dist/` folder with production-ready files.

**Backend:**
Consider using environment variables for production MongoDB URI and enabling CORS properly for your production domain.

### Code Quality

Run the linter:
```bash
cd client
npm run lint
```

## 🔒 Security Notes

- Never commit `.env` files to version control
- Keep Firebase API keys secure
- Use environment variables for all sensitive data
- The `client/src/firebase/firebase.js` file is gitignored - you must create it locally

## 📄 License

This project is for educational purposes.

## 🤝 Contributing

This is a personal learning project. Feel free to fork and experiment!

## 📧 Support

For issues or questions, please open an issue in the repository.

---

**Happy Coaching! 🎯**
