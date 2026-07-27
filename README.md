# ResumeAI - Project Documentation

## Overview
ResumeAI is an AI-powered resume analysis and career development mobile application built with React Native and Expo. It provides comprehensive resume analysis, job matching, interview preparation, and career guidance using advanced AI models.

**Version:** 2.4.2  
**Platform:** iOS, Android (Expo Go compatible)  
**Bundle ID:** com.resumeai.app

---

## Tech Stack

### Core Framework
| Technology | Version | Purpose |
|------------|---------|---------|
| React Native | 0.81.5 | Mobile UI framework |
| Expo | 54.0.0 | Development platform & tooling |
| TypeScript | 5.9.3 | Type-safe development |
| Expo Router | 6.0.24 | File-based routing |

### UI & Styling
| Technology | Version | Purpose |
|------------|---------|---------|
| NativeWind | 4.2.6 | TailwindCSS for React Native |
| TailwindCSS | 3.3.2 | Utility-first CSS |
| React Native Reanimated | 3.17.0 | Smooth animations |
| React Native Gesture Handler | 2.24.0 | Touch/gesture handling |
| Lucide React Native | 1.24.0 | Icon library |
| Victory Native | 41.26.0 | Charts & data visualization |
| Expo Linear Gradient | 15.0.0 | Gradient backgrounds |

### State Management
| Technology | Version | Purpose |
|------------|---------|---------|
| Zustand | 5.0.14 | Lightweight state management |
| React Query (TanStack) | 5.101.2 | Server state management |

### Backend & Database
| Technology | Version | Purpose |
|------------|---------|---------|
| Supabase JS | 2.110.6 | Backend-as-a-Service (Auth, DB, Storage) |
| Axios | 1.18.1 | HTTP client |

### AI & Document Processing
| Technology | Version | Purpose |
|------------|---------|---------|
| Groq API | - | AI inference (Llama 3.3 70B) |
| pdfjs-dist | 3.11.174 | PDF text extraction |
| mammoth | 1.12.0 | DOCX text extraction |

### Storage & Security
| Technology | Version | Purpose |
|------------|---------|---------|
| AsyncStorage | 2.2.0 | Local key-value storage |
| Expo SecureStore | 15.0.0 | Encrypted secure storage |

### Fonts
| Font | Source |
|------|--------|
| HankenGrotesk (400, 600, 700, 800) | @expo-google-fonts |
| Inter (400, 500, 600) | @expo-google-fonts |
| Geist (500, 600) | @expo-google-fonts |

---

## Project Structure

```
resume-ai/
├── app/                          # Expo Router pages
│   ├── _layout.tsx               # Root layout with ThemeProvider
│   ├── index.tsx                 # Landing/splash screen
│   ├── (auth)/                   # Authentication screens
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   ├── forgot-password.tsx
│   │   └── onboarding.tsx
│   ├── (tabs)/                   # Main tab navigation
│   │   ├── _layout.tsx           # Tab bar configuration
│   │   ├── index.tsx             # Home screen
│   │   ├── reviews.tsx           # Resume reviews list
│   │   ├── jobs.tsx              # Job matching
│   │   ├── assistant.tsx         # AI chat assistant
│   │   └── profile.tsx           # User profile
│   ├── resume/                   # Resume-related screens
│   │   ├── upload.tsx            # File upload/paste
│   │   ├── processing.tsx        # Analysis progress
│   │   ├── analysis.tsx          # Analysis results
│   │   └── improve.tsx           # Resume improvement
│   ├── interview/                # Interview preparation
│   │   ├── mock.tsx              # Mock interview
│   │   └── questions.tsx         # Practice questions
│   ├── career/                   # Career development
│   │   └── roadmap.tsx           # Career roadmap
│   ├── applications/             # Job application tracker
│   │   └── tracker.tsx
│   ├── notifications.tsx         # Notifications
│   ├── premium.tsx               # Premium features
│   └── settings.tsx              # App settings
├── components/                   # Reusable UI components
│   ├── ui/                       # Base UI components
│   │   ├── Button/
│   │   ├── Card/
│   │   ├── Input/
│   │   ├── Badge/
│   │   ├── Modal/
│   │   ├── Loading/
│   │   ├── ProgressBar/
│   │   ├── Chip/
│   │   ├── Skeleton/
│   │   ├── Avatar/
│   │   └── EmptyState/
│   ├── design-system/            # Advanced design components
│   │   ├── Badge.tsx
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Charts.tsx
│   │   ├── EmptyState.tsx
│   │   ├── Input.tsx
│   │   ├── Modal.tsx
│   │   ├── Skeleton.tsx
│   │   └── Typography.tsx
│   ├── charts/                   # Chart components
│   └── resume/                   # Resume-specific components
├── constants/                    # App constants & theme
│   ├── index.ts                  # Barrel export
│   ├── theme.ts                  # Light/dark theme definitions
│   ├── colors.ts                 # Color palette
│   ├── spacing.ts                # Spacing & layout tokens
│   ├── typography.ts             # Font styles
│   ├── endpoints.ts              # API endpoints & config
│   ├── routes.ts                 # Route constants
│   └── layout.ts                 # Layout constants
├── hooks/                        # Custom React hooks
│   ├── index.ts
│   ├── useColors.ts              # Theme color hook
│   └── useDB.ts                  # Database hook
├── lib/                          # Library configurations
│   └── theme.tsx                 # Theme context & provider
├── services/                     # API & business logic
│   ├── index.ts
│   ├── aiService.ts              # Legacy AI service
│   ├── authService.ts            # Authentication
│   ├── resumeService.ts          # Resume CRUD
│   ├── storageService.ts         # File storage
│   ├── jobService.ts             # Job operations
│   ├── ai/                       # AI processing module
│   │   ├── aiService.ts          # Groq API integration
│   │   ├── prompts.ts            # AI prompt templates
│   │   ├── validator.ts          # Response validation
│   │   ├── parser.ts             # Text extraction (pdf.js/mammoth)
│   │   ├── pipeline.ts           # Analysis pipelines
│   │   └── index.ts
│   └── backend/                  # Backend services
├── store/                        # Zustand state stores
│   ├── index.ts
│   ├── authStore.ts              # Authentication state
│   ├── aiStore.ts                # AI analysis state
│   ├── resumeStore.ts            # Resume data state
│   ├── applicationStore.ts       # Job applications state
│   └── settingsStore.ts          # User settings state
├── types/                        # TypeScript type definitions
│   ├── index.ts
│   ├── user.ts                   # User types
│   ├── resume.ts                 # Resume types
│   ├── ai.ts                     # AI analysis types
│   ├── interview.ts              # Interview types
│   ├── jobs.ts                   # Job types
│   └── database.ts               # Database types
├── utils/                        # Utility functions
│   ├── index.ts
│   ├── asyncStorage.ts           # AsyncStorage wrapper
│   ├── secureStorage.ts          # SecureStore wrapper
│   ├── validators.ts             # Form validation
│   ├── formatter.ts              # Data formatting
│   ├── helpers.ts                # Helper functions
│   └── pdfExtract.ts             # PDF extraction fallback
├── supabase/                     # Supabase configuration
│   ├── functions/                # Edge functions
│   │   └── extract-text/         # Text extraction function
│   │       └── index.ts
│   └── migrations/               # Database migrations
├── assets/                       # Static assets
│   ├── icon.png
│   ├── splash.png
│   └── ...
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── babel.config.js
├── app.json
└── .env                          # Environment variables
```

---

## Features

### 1. Resume Analysis
- **PDF Support:** Text extraction via pdf.js (FlateDecode, content streams)
- **DOCX Support:** Text extraction via mammoth library
- **OCR Fallback:** Supabase Edge Function for server-side extraction
- **AI Analysis:** Comprehensive resume scoring (ATS, grammar, formatting, readability)
- **Section Detection:** Automatic detection of Summary, Experience, Education, Skills, etc.

### 2. AI Chat Assistant
- Real-time chat with AI career advisor
- Context-aware responses based on uploaded resume
- Suggested prompts for common queries
- Keyboard-aware input with smooth animations

### 3. Job Matching
- Paste job descriptions for analysis
- Match score calculation
- Skills gap analysis
- Interview probability estimation

### 4. Interview Preparation
- Mock interview sessions
- Behavioral, technical, and HR questions
- Answer evaluation with scoring
- Practice mode with feedback

### 5. Career Development
- Career roadmap generation
- Skill gap analysis
- Learning resource recommendations
- Career path suggestions

### 6. Application Tracker
- Track job applications
- Status management
- Application history

---

## AI Integration

### Groq API (Primary)
- **Model:** Llama 3.3 70B Versatile
- **Base URL:** https://api.groq.com/openai/v1
- **Free Tier:** 30 RPM, 14,400 requests/day
- **Features:** JSON mode, configurable temperature

### Prompt Engineering
- System prompts for each analysis type
- Structured JSON output schemas
- Response validation & fallbacks
- Temperature tuning per use case

### Analysis Types
| Analysis | Temperature | Max Tokens |
|----------|-------------|------------|
| Full Resume | 0.3 | 4000 |
| ATS Analysis | 0.2 | 3000 |
| Grammar | 0.1 | 3000 |
| Formatting | 0.2 | 2000 |
| Job Match | 0.3 | 3000 |
| Rewrite | 0.5 | 2000 |
| Cover Letter | 0.7 | 2000 |
| Interview Questions | 0.7 | 3000 |
| Chat | 0.7 | 1500 |

---

## Backend (Supabase)

### Authentication
- Email/Password authentication
- Google OAuth
- Apple Sign-In
- Guest mode
- Session persistence

### Database Tables
- `profiles` - User profiles
- `resumes` - Uploaded resumes
- `resume_reviews` - Analysis results
- `job_matches` - Job matching data
- `applications` - Job applications
- `interview_sessions` - Interview practice
- `user_settings` - User preferences
- `notifications` - App notifications

### Edge Functions
- `extract-text` - PDF/DOCX text extraction (pdf.js + mammoth)

### Storage
- Resume file storage (PDF, DOCX)
- User avatar storage

---

## Design System

### Theme
- **Dark Mode:** Primary (default)
- **Light Mode:** Supported
- **Colors:** Material Design 3 inspired palette
- **Glass Effect:** Semi-transparent backgrounds

### Typography
- **Display:** HankenGrotesk 800 (48px)
- **Headlines:** HankenGrotesk 600-700 (20-32px)
- **Body:** Inter 400 (14-18px)
- **Labels:** Geist 500-600 (12-16px)

### Spacing
- **Base Unit:** 8px
- **Scale:** xs(4), base(8), sm(12), md(16), lg(24), xl(32), 2xl(48)

### Border Radius
- **Scale:** sm(4), DEFAULT(8), md(12), lg(16), xl(24), 2xl(32), full(9999)

---

## Environment Variables

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EXPO_PUBLIC_GROQ_API_KEY=your-groq-api-key
```

---

## Scripts

```bash
# Development
npm start              # Start Expo dev server
npm run android        # Start on Android
npm run ios            # Start on iOS
npm run web            # Start on web

# Build
eas build --platform android
eas build --platform ios
```

---

## Known Issues & Fixes

### 1. PDF Text Extraction
**Issue:** pdf.js requires worker configuration  
**Fix:** Set `GlobalWorkerOptions.workerSrc` or use Edge Function fallback

### 2. Keyboard Avoiding
**Issue:** Input hidden behind keyboard  
**Fix:** Manual keyboard height tracking with dynamic padding

### 3. Tab Bar Transparency
**Issue:** Content visible through tab bar  
**Fix:** Use solid opaque colors instead of rgba

---

## Performance Considerations

- **Lazy Loading:** Screen-based code splitting via Expo Router
- **Image Optimization:** SVG icons, no heavy bitmaps
- **State Management:** Zustand for minimal re-renders
- **Caching:** React Query for server state caching
- **Animations:** Native driver for 60fps animations

---

## Security

- **SecureStore:** Sensitive data (tokens, API keys)
- **Supabase RLS:** Row-level security policies
- **Input Validation:** Zod schemas for form validation
- **HTTPS:** All API calls over HTTPS

---

## Testing

- **Unit Tests:** Jest (configured but minimal)
- **E2E Tests:** Not implemented
- **Manual Testing:** Primary testing method

---

## Deployment

### Expo Go (Development)
```bash
expo start
```

### Production Build
```bash
eas build --platform all
eas submit --platform all
```

### Supabase Functions
```bash
supabase functions deploy extract-text
```

---

## Dependencies Summary

| Category | Count | Key Packages |
|----------|-------|--------------|
| Core | 5 | react, react-native, expo, typescript |
| UI | 8 | nativewind, reanimated, lucide, victory |
| State | 2 | zustand, react-query |
| Backend | 2 | supabase-js, axios |
| AI | 3 | groq api, pdfjs-dist, mammoth |
| Storage | 2 | async-storage, secure-store |
| Forms | 2 | react-hook-form, zod |
| **Total** | **~45** | |

---

## Version History

- **v2.5.0** - Current version: Restored original Bento-style UI, removed Guest mode, and finalized NativeWind v4 migration.
- **v2.4.2** - Migrated to NativeWind v4 (removed deprecated `styled` function) to resolve startup crashes and runtime errors.
- **v2.4.1** - Removed `expo-updates` to resolve startup IOException in Expo Go, and optimized native auth fallbacks.
- **v2.4.0** - Fixed startup loading issues, added `metro.config.js`, and implemented data synchronization across all core screens.
- **v2.3.0** - AI chat assistant, job matching
- **v2.2.0** - Interview preparation, career roadmap
- **v2.1.0** - Resume analysis, upload flow
- **v2.0.0** - Initial release with Supabase backend

---

## Author

**Mehran Khan**  
ResumeAI Development

---

## License

Private - All rights reserved
