# TalentSport AI

Empower athletes and coaches with AI-driven assessments, personalized training recommendations, and structured career pathways, solving the problem of identifying and developing hidden athletic talent in rural India.

## 🚀 Features

### Core Functionality
- **AI Video Analysis**: Upload training videos for instant AI-powered performance analysis
- **Personalized Training Plans**: AI-generated 8-week progressive training programs
- **Performance Tracking**: Interactive dashboards with progress charts and goal tracking
- **Coach-Athlete Collaboration**: Real-time messaging and feedback system
- **Multi-Role Support**: Separate dashboards for Athletes, Coaches, and Admins

### Technical Features
- **Next.js 14** with App Router
- **TypeScript** for type safety
- **Tailwind CSS** for modern UI
- **Prisma** with SQLite database
- **NextAuth.js** for authentication
- **Google Gemini AI** for video analysis and training plan generation
- **Responsive Design** with mobile-first approach

## 🛠️ Setup Instructions

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Google Generative AI API key

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd talentsport-ai
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env.local` file in the root directory:
   ```env
   NEXTAUTH_URL=http://localhost:3000
   NEXTAUTH_SECRET=your-secret-key-here
   GOOGLE_GENERATIVE_AI_API_KEY=your-gemini-api-key
   ```

4. **Set up the database**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

5. **Create uploads directory**
   ```bash
   mkdir -p public/uploads/videos
   ```

6. **Start the development server**
   ```bash
   npm run dev
   ```

7. **Open your browser**
   Navigate to `http://localhost:3000`

## 📱 Usage

### For Athletes
1. **Sign up** as an Athlete
2. **Complete your profile** with sport, age, and other details
3. **Upload training videos** for AI analysis
4. **View performance insights** and recommendations
5. **Track progress** with interactive charts
6. **Receive training plans** from your coach

### For Coaches
1. **Sign up** as a Coach
2. **Complete your profile** with certifications and expertise
3. **Add athletes** to your coaching roster
4. **View athlete assessments** and performance data
5. **Generate AI training plans** for your athletes
6. **Communicate** through the messaging system

### For Admins
1. **Access admin dashboard** (requires admin role)
2. **Manage all users** on the platform
3. **View platform analytics** and activity
4. **Monitor system health** and performance

## 🏗️ Project Structure

```
talentsport-ai/
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   ├── auth/              # Authentication pages
│   ├── athlete/           # Athlete dashboard and features
│   ├── coach/             # Coach dashboard and features
│   ├── admin/             # Admin dashboard
│   └── globals.css        # Global styles
├── components/            # Reusable UI components
│   └── ui/               # Shadcn/ui components
├── lib/                  # Utility functions and configurations
├── prisma/               # Database schema and migrations
└── public/               # Static assets and uploads
```

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/[...nextauth]` - NextAuth.js endpoints

### Athlete APIs
- `GET /api/athlete/dashboard` - Get athlete dashboard data
- `POST /api/athlete/upload` - Upload video for analysis

### Coach APIs
- `GET /api/coach/dashboard` - Get coach dashboard data
- `GET /api/coach/athletes` - Get coach's athletes
- `GET /api/coach/training-plans` - Get training plans
- `POST /api/coach/generate-training-plan` - Generate AI training plan

### Admin APIs
- `GET /api/admin/dashboard` - Get admin dashboard data

## 🎨 UI Components

The project uses a custom component library built on:
- **Radix UI** primitives
- **Tailwind CSS** for styling
- **Class Variance Authority** for component variants
- **Lucide React** for icons

## 🤖 AI Integration

### Google Gemini AI
- **Video Analysis**: Analyzes uploaded videos and provides structured feedback
- **Training Plan Generation**: Creates personalized 8-week training programs
- **Performance Insights**: Generates recommendations based on athlete data

### AI Features
- Overall performance scoring (0-100)
- Strengths and weaknesses identification
- Personalized recommendations
- Progressive training plan structure

## 🗄️ Database Schema

### Key Models
- **User**: Authentication and role management
- **Athlete**: Athlete-specific profile data
- **Coach**: Coach-specific profile data
- **Video**: Uploaded training videos
- **Assessment**: AI analysis results
- **TrainingPlan**: AI-generated training programs
- **Goal**: Athlete goals and progress tracking
- **Message**: Coach-athlete communication

## 🔒 Security Features

- **Role-based access control** (RBAC)
- **Secure file uploads** with validation
- **Password hashing** with bcrypt
- **Session management** with NextAuth.js
- **Input validation** and sanitization

## 📱 Mobile & Accessibility

- **Responsive design** for all screen sizes
- **Mobile-first** approach
- **Accessibility features** for screen readers
- **Touch-friendly** interface elements

## 🚀 Deployment

### Environment Setup
1. Set up production environment variables
2. Configure database (PostgreSQL recommended for production)
3. Set up file storage (AWS S3 or similar)
4. Configure AI API keys

### Build and Deploy
```bash
npm run build
npm start
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## 🔮 Future Enhancements

- Real-time video analysis with computer vision
- Advanced performance analytics
- Mobile app development
- Integration with wearable devices
- Multi-language support (Hindi, regional languages)
- Offline capabilities for rural users
- Voice instructions for accessibility

---

Built with ❤️ for the athletic community in rural India.
