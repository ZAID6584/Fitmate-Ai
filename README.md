# FitMate AI - Your Personal Gym Companion

![Status](https://img.shields.io/badge/Status-Active-brightgreen) ![License](https://img.shields.io/badge/License-MIT-blue) ![Version](https://img.shields.io/badge/Version-1.0.0-blue)

**FitMate AI** is a comprehensive AI-powered fitness and gym management application that combines modern web technologies with intelligent coaching. Designed for both gym members and administrators, FitMate streamlines workout tracking, class booking, crowd management, and personalized fitness guidance using Google's Generative AI.

---

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Installation](#installation)
- [Environment Setup](#environment-setup)
- [Available Scripts](#available-scripts)
- [Key Features in Detail](#key-features-in-detail)
- [Project Architecture](#project-architecture)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features

### 👤 User Features
- **Authentication**: Secure user signup and login with role-based access
- **AI Coach**: Personalized workout recommendations using Google Gemini AI
- **Workout Logger**: Log daily workouts with exercises, duration, and calories burned
- **Progress Tracking**: Visualize fitness progress with interactive charts and statistics
- **Class Booking**: Browse and book fitness classes with real-time availability
- **Crowd Tracker**: Check gym crowd levels before visiting
- **Nutrition Planning**: AI-powered nutrition recommendations
- **QR Code Check-in**: Quick gym check-in using QR scanner
- **Feedback System**: Submit gym feedback and suggestions
- **Today's Plan**: View daily workout plan and progress

### 👨‍💼 Admin Features
- **Admin Dashboard**: Comprehensive analytics and gym management
- **Check-in Management**: Monitor member check-ins and attendance
- **User Management**: Manage gym members and roles
- **Class Management**: Create and manage fitness classes
- **Feedback Review**: View and manage member feedback

### 🤖 AI Integration
- Google Generative AI (Gemini) integration for:
  - Personalized workout recommendations
  - Form correction guidance
  - Nutrition planning
  - Fitness goal optimization

---

## 🛠 Tech Stack

### Frontend
- **React 18.3** - UI library
- **TypeScript 5.8** - Type safety
- **Vite 7.2** - Build tool and dev server
- **React Router 6.30** - Client-side routing
- **TanStack React Query 5.83** - Server state management

### UI & Styling
- **Tailwind CSS 3.4** - Utility-first CSS framework
- **shadcn/ui** - High-quality React components
- **Lucide React 0.462** - Icon library
- **Recharts 2.15** - Data visualization and charts
- **Sonner 1.7** - Toast notifications

### Backend & Database
- **Supabase 2.87** - PostgreSQL database, authentication, and real-time capabilities
- **React Hook Form 7.61** - Efficient form handling
- **Zod 3.25** - Schema validation

### AI & External Services
- **Google Generative AI 0.24** - Gemini API for AI features

### Development Tools
- **ESLint 9.32** - Code linting
- **PostCSS 8.5** - CSS processing
- **Autoprefixer 10.4** - Vendor prefixes

---

## 📁 Project Structure

```
FitMate-main/
├── src/
│   ├── components/
│   │   ├── ui/                      # shadcn/ui components (accordion, button, dialog, etc.)
│   │   ├── layout/
│   │   │   ├── AppLayout.tsx        # Main app layout wrapper
│   │   │   ├── BottomNav.tsx        # Bottom navigation bar
│   │   │   └── Header.tsx           # Top header component
│   │   ├── ChatBot.tsx              # AI chatbot component
│   │   ├── ClassBooking.tsx         # Class booking interface
│   │   ├── CrowdTracker.tsx         # Gym crowd level tracker
│   │   ├── ProgressWidget.tsx       # Progress display widget
│   │   ├── ProtectedRoute.tsx       # Route protection middleware
│   │   ├── QRScanner.tsx            # QR code scanner
│   │   ├── StatCard.tsx             # Statistics card component
│   │   ├── TodayPlan.tsx            # Daily plan display
│   │   └── WorkoutLogger.tsx        # Workout logging interface
│   │
│   ├── pages/
│   │   ├── Index.tsx                # Dashboard/Home page
│   │   ├── UserLogin.tsx            # User login page
│   │   ├── UserSignup.tsx           # User registration page
│   │   ├── RoleSelection.tsx        # Role selection (User/Admin)
│   │   ├── AdminLogin.tsx           # Admin login page
│   │   ├── AdminDashboard.tsx       # Admin dashboard
│   │   ├── CheckInManagement.tsx    # Check-in management page
│   │   ├── Workouts.tsx             # Workout management page
│   │   ├── Nutrition.tsx            # Nutrition planning page
│   │   ├── Progress.tsx             # Progress tracking page
│   │   ├── AICoach.tsx              # AI coach page
│   │   ├── Feedback.tsx             # Feedback submission page
│   │   └── NotFound.tsx             # 404 page
│   │
│   ├── contexts/
│   │   ├── AuthContext.tsx          # Authentication context
│   │   └── FeedbackContext.tsx      # Feedback context
│   │
│   ├── hooks/
│   │   ├── useBookingSystem.ts      # Class booking logic
│   │   ├── useCheckInSystem.ts      # Check-in logic
│   │   ├── useFeedbackSystem.ts     # Feedback management
│   │   ├── useMemberSystem.ts       # Member management
│   │   ├── useProgressSystem.ts     # Progress tracking
│   │   ├── useWorkoutSystem.ts      # Workout management
│   │   ├── use-mobile.tsx           # Mobile detection hook
│   │   └── use-toast.ts             # Toast notifications hook
│   │
│   ├── lib/
│   │   ├── supabase.ts              # Supabase client setup
│   │   ├── gemini.ts                # Google Gemini API integration
│   │   └── utils.ts                 # Utility functions
│   │
│   ├── utils/
│   │   └── testKeys.ts              # Test credentials/keys
│   │
│   ├── App.tsx                      # Main App component with routing
│   ├── main.tsx                     # Entry point
│   ├── index.css                    # Global styles
│   └── App.css                      # App-specific styles
│
├── public/                          # Static assets
├── .env                             # Environment variables (create from .env.example)
├── .env.example                     # Environment template
├── package.json                     # Dependencies and scripts
├── tsconfig.json                    # TypeScript configuration
├── tsconfig.app.json                # App TypeScript config
├── tsconfig.node.json               # Node TypeScript config
├── vite.config.ts                   # Vite configuration
├── tailwind.config.ts               # Tailwind CSS configuration
├── postcss.config.js                # PostCSS configuration
├── eslint.config.js                 # ESLint configuration
├── index.html                       # HTML entry point
├── SETUP.md                         # Setup guide
├── SUPABASE_SETUP.md                # Supabase database setup
├── API_STATUS.md                    # API status documentation
└── ENV_TEST.md                      # Environment testing guide
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v18 or higher) - [Install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)
- **npm** or **bun** package manager
- A **Supabase account** - [Sign up free](https://app.supabase.com)
- **Google API key** for Gemini AI - [Get key](https://makersuite.google.com/app/apikey)

---

## 📦 Installation

### Step 1: Clone the Repository
```bash
git clone https://github.com/MohammedShoaib-dev/FitMate2.0.git
cd FitMate-main
```

### Step 2: Install Dependencies
```bash
npm install
# or
bun install
```

### Step 3: Setup Environment Variables
Create a `.env` file in the project root (copy from `.env.example`):

```bash
cp .env.example .env
```

Then update it with your credentials (see [Environment Setup](#environment-setup))

### Step 4: Start Development Server
```bash
npm run dev
```

The app will be available at `http://localhost:8080`

---

## ⚙️ Environment Setup

### 1. Supabase Configuration

1. Create a project at [https://app.supabase.com](https://app.supabase.com)
2. Go to **Project Settings → API**
3. Copy your credentials to `.env`:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

### 2. Google Gemini AI Setup

1. Visit [https://makersuite.google.com/app/apikey](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Add to `.env`:

```env
VITE_GEMINI_API_KEY=your-gemini-api-key
```

### 3. Database Setup

Run the SQL commands from [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) in your Supabase SQL Editor to create required tables.

### Complete `.env` File
```env
# Supabase
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key

# Google Gemini
VITE_GEMINI_API_KEY=your-gemini-key
```

---

## 📜 Available Scripts

```bash
# Development server with hot reload
npm run dev

# Build for production
npm run build

# Build in development mode
npm run build:dev

# Preview production build locally
npm run preview

# Run linter to check code quality
npm lint

# Fix linting issues
npm lint --fix
```

---

## 🎯 Key Features in Detail

### 🤖 AI Coach
- Real-time workout recommendations based on user profile
- Form correction suggestions with exercise details
- Personalized training plans adapted to goals
- Nutrition guidance and meal planning

### 📊 Progress Tracking
- Interactive charts showing workout trends
- Calorie burn statistics
- Weight and strength progress monitoring
- Weekly/monthly performance reports
- Personal records (PRs) tracking

### 📚 Class Booking System
- Browse available fitness classes
- Real-time availability
- Class capacity management
- Booking confirmation
- Cancellation support

### 📍 Check-in Management
- QR code-based check-in
- Real-time attendance tracking
- Crowd level monitoring
- Check-in history and analytics

### 💬 Feedback System
- Easy feedback submission
- Category-based feedback (facility, staff, classes, etc.)
- Feedback review by admins
- Response and resolution tracking

---

## 🏗 Project Architecture

### State Management
- **React Context API** - Authentication and Feedback state
- **TanStack React Query** - Server state and caching
- **Local Component State** - UI state with React hooks

### Authentication Flow
1. User selects role (User/Admin)
2. Login/Signup credentials validated
3. Supabase authentication
4. JWT token stored and managed
5. Protected routes enforce auth
6. ProtectedRoute wrapper checks auth status

### Routing
- Public routes: Login, Signup, Role Selection
- Protected routes: Dashboard, Workouts, Progress, etc.
- Admin routes: Admin Dashboard, Check-in Management
- Fallback: 404 Not Found page

### Data Flow
```
UI Components → Custom Hooks → Supabase / Google API
                  ↓
              Context / React Query
                  ↓
              UI Re-render
```

---

## 🛡️ Security Features

- ✅ Protected routes with role-based access control
- ✅ JWT authentication via Supabase
- ✅ CORS-enabled API calls
- ✅ Form validation with Zod
- ✅ Secure environment variable handling
- ✅ Row-level security in Supabase

---

## 🔧 Development Workflow

### Adding a New Component
1. Create file in `src/components/`
2. Use TypeScript for type safety
3. Follow existing component patterns
4. Import and use in pages

### Adding a New Page
1. Create file in `src/pages/`
2. Add route in `App.tsx`
3. Wrap with `<ProtectedRoute>` if needed
4. Use custom hooks for business logic

### Creating Custom Hooks
1. Create file in `src/hooks/`
2. Use React hooks and custom logic
3. Export hook for component usage

---

## 🐛 Troubleshooting

### Blank Screen on Load
- Check browser console for errors (F12)
- Verify `.env` file has all required variables
- Ensure Supabase tables are created
- Check network tab for API failures

### API Errors
- Verify Supabase credentials in `.env`
- Check Supabase dashboard for table creation
- Ensure Google API key is valid
- Review browser console for detailed errors

### Build Issues
- Delete `node_modules` and `package-lock.json`
- Run `npm install` again
- Check TypeScript errors with `npm run lint`

---

## 📚 Documentation

- [Setup Guide](./SETUP.md) - Detailed setup instructions
- [Supabase Database Setup](./SUPABASE_SETUP.md) - Database schema and tables
- [API Status](./API_STATUS.md) - API endpoint status
- [Environment Testing](./ENV_TEST.md) - Environment configuration testing

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👤 Author

**Mohammed Shoaib**
- GitHub: [@MohammedShoaib-dev](https://github.com/MohammedShoaib-dev)

---

## 🙏 Acknowledgments

- [shadcn/ui](https://ui.shadcn.com/) - Beautiful React components
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS
- [Supabase](https://supabase.com/) - Open source Firebase alternative
- [Google Generative AI](https://ai.google.dev/) - Gemini API
- [Vite](https://vitejs.dev/) - Next generation frontend tooling

---

## 📞 Support

For support, please open an issue on GitHub or contact the development team.

---

**Made with ❤️ by the FitMate Team**
