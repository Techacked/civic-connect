# Connect Civic Vision

A comprehensive civic engagement platform that empowers citizens to report and track local infrastructure issues using AI-powered image recognition and community-driven solutions.

## 🚀 Features

### Core Functionality
- **AI-Powered Issue Detection**: Automatic categorization of civic issues using machine learning image recognition
- **Real-time GPS Location**: Automatic location detection for precise issue reporting
- **Multi-modal Evidence**: Support for photos, audio notes, and text descriptions
- **Community Feed**: View and engage with reports from other community members
- **Gamification**: Points system and leaderboards to encourage civic participation
- **Real-time Notifications**: Stay updated on report status and community activity

### User Features
- **Report Creation**: Easy-to-use interface for submitting civic issues
- **Report Tracking**: Monitor the status and progress of submitted reports
- **Community Interaction**: Upvote reports, comment, and collaborate on solutions
- **AI Assistant**: Get guidance and support for civic reporting
- **Profile Management**: Track personal contribution and achievements

### Administrative Features
- **Priority Scoring**: AI-driven priority assignment for efficient resolution
- **Duplicate Detection**: Automatic identification of similar reports
- **Analytics Dashboard**: Insights into community engagement and issue resolution rates

## 🏗️ Architecture

### Frontend (React + TypeScript)
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **UI Library**: Shadcn/ui with Radix UI primitives
- **Styling**: Tailwind CSS with custom civic theme
- **State Management**: React Query for server state, Context API for auth
- **Mobile**: Capacitor for iOS/Android deployment

### Backend Services

#### Main Backend (Node.js/Express)
- **Runtime**: Node.js with Express 5
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT with bcryptjs
- **File Upload**: Multer for handling media uploads
- **CORS**: Enabled for cross-origin requests

#### ML Service (Python)
- **Framework**: Flask with TensorFlow/Keras
- **Model**: Custom CNN for image classification
- **Categories**: Potholes, graffiti, trash, traffic issues, etc.
- **API**: RESTful endpoints for prediction requests

### Infrastructure
- **Authentication**: Firebase Auth
- **Database**: Firebase Firestore (primary), MongoDB (backend)
- **Storage**: Firebase Storage for media files
- **Real-time**: Firebase Realtime Database for notifications
- **Deployment**: Firebase Hosting, Railway/Render for backend

## 📁 Project Structure

```
connect-civic-vision-main/
├── src/                          # Frontend React application
│   ├── components/               # Reusable UI components
│   │   ├── ui/                   # Shadcn/ui components
│   │   └── layout/               # Layout components
│   ├── screens/                  # Main application screens
│   ├── services/                 # API and service layer
│   ├── firebase/                 # Firebase services
│   ├── core/                     # Core functionality (Auth, etc.)
│   └── lib/                      # Utility libraries
├── becckend/                     # Backend services
│   └── my-backend/               # Main Express.js server
│       ├── routes/               # API routes
│       ├── models/               # Database models
│       ├── middleware/           # Express middleware
│       └── server.js             # Main server file
├── ML/                           # Machine Learning service
│   ├── saved_model/              # Trained ML models
│   ├── uploads/                  # Temporary file storage
│   ├── predict.py                # ML prediction logic
│   └── server.js                 # Flask server
├── public/                       # Static assets
├── capacitor.config.ts           # Mobile app configuration
└── firebase.json                 # Firebase configuration
```

## 🛠️ Installation & Setup

### Prerequisites
- Node.js 18+ and npm
- Python 3.8+ with pip
- MongoDB (local or cloud)
- Firebase project with Firestore enabled
- Git

### Frontend Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd connect-civic-vision-main
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   Create `.env.local` file in the root directory:
   ```env
   VITE_FIREBASE_API_KEY=your_firebase_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_API_BASE_URL=http://localhost:5000
   VITE_ML_API_URL=http://localhost:5001
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd becckend/my-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   Create `.env` file:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/civic-vision
   JWT_SECRET=your_jwt_secret_key
   FIREBASE_PROJECT_ID=your_project_id
   ```

4. **Start the server**
   ```bash
   npm run dev
   ```

### ML Service Setup

1. **Navigate to ML directory**
   ```bash
   cd ML
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Start the ML server**
   ```bash
   npm start
   # or
   node server.js
   ```

### Mobile App Setup

1. **Install Capacitor CLI globally**
   ```bash
   npm install -g @capacitor/cli
   ```

2. **Add platforms**
   ```bash
   npx cap add android
   npx cap add ios
   ```

3. **Build and sync**
   ```bash
   npm run build
   npx cap sync
   ```

4. **Run on device/emulator**
   ```bash
   npx cap run android  # for Android
   npx cap run ios      # for iOS
   ```

## 🚀 Usage

### For Citizens
1. **Sign Up/Login**: Create an account or sign in with existing credentials
2. **Report Issues**: Use the camera or gallery to capture evidence, add descriptions
3. **AI Assistance**: Let AI automatically categorize your reports
4. **Track Progress**: Monitor report status and resolution updates
5. **Engage Community**: View community feed, upvote important issues

### For Administrators
1. **Monitor Reports**: View all submitted reports with priority scoring
2. **Manage Resolution**: Update report status and add resolution notes
3. **Analytics**: Access community engagement metrics
4. **User Management**: Moderate users and content

## 🔧 API Documentation

### Main Backend Endpoints

#### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile

#### Reports
- `GET /api/reports` - Get all reports
- `POST /api/reports` - Create new report
- `GET /api/reports/:id` - Get specific report
- `PUT /api/reports/:id` - Update report status
- `DELETE /api/reports/:id` - Delete report

#### Chat/AI Assistant
- `POST /api/chat` - Send message to AI assistant

### ML Service Endpoints
- `POST /predict` - Classify image and return category prediction

## 🤖 AI/ML Features

### Image Classification
- **Supported Categories**:
  - Potholes
  - Street lights
  - Trash/cleanup
  - Graffiti
  - Traffic issues
  - Water problems
  - Noise complaints
  - Other

### Model Training
The ML model is trained on a dataset of civic issue images and can be retrained with new data:

```python
# Example training script
from predict import train_model
train_model('path/to/training/data')
```

## 📱 Mobile Features

### Native Capabilities
- **Camera Access**: Capture photos directly in the app
- **GPS Location**: Automatic location detection
- **Offline Support**: Basic functionality without internet
- **Push Notifications**: Real-time updates on report status
- **Biometric Auth**: Fingerprint/Face ID support

### Platform Specific
- **iOS**: Full iOS integration with native features
- **Android**: Material Design 3 implementation

## 🔒 Security & Privacy

### Data Protection
- **Encryption**: All data encrypted in transit and at rest
- **GDPR Compliance**: User data handling follows GDPR guidelines
- **Anonymous Reporting**: Option to submit reports anonymously

### Authentication
- **Firebase Auth**: Secure authentication with multiple providers
- **JWT Tokens**: Secure API access with token-based authentication
- **Role-based Access**: Different permissions for users and admins

## 📊 Analytics & Metrics

### User Engagement
- **Report Submission Rate**: Track daily/weekly report volumes
- **User Retention**: Monitor active user engagement
- **Community Participation**: Measure upvotes, comments, and shares

### Issue Resolution
- **Resolution Time**: Average time from submission to resolution
- **Success Rate**: Percentage of reports successfully resolved
- **Priority Distribution**: Breakdown of high/medium/low priority issues

## 🧪 Testing

### Frontend Testing
```bash
npm run test
```

### Backend Testing
```bash
cd becckend/my-backend
npm test
```

### ML Testing
```bash
cd ML
python test.py
```

## 🚀 Deployment

### Frontend Deployment
```bash
npm run build
firebase deploy --only hosting
```

### Backend Deployment
```bash
# Using Railway/Render/Vercel
git push origin main
```

### Mobile Deployment
```bash
npx cap build android
npx cap build ios
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow TypeScript best practices
- Use ESLint and Prettier for code formatting
- Write comprehensive tests for new features
- Update documentation for API changes

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Smart India Hackathon for the inspiration
- Open source community for the amazing tools and libraries
- Citizens who contribute to making their communities better

## 📞 Support

For support, email support@connectcivicvision.com or join our Discord community.

---

**Made with ❤️ for better communities**
