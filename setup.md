# TalentSport AI - Setup Guide

## Quick Start

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Create environment file**
   Create `.env.local` with:
   ```env
   NEXTAUTH_URL=http://localhost:3000
   NEXTAUTH_SECRET=your-secret-key-here
   GOOGLE_GENERATIVE_AI_API_KEY=your-gemini-api-key
   ```

3. **Set up database**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

4. **Create uploads directory**
   ```bash
   mkdir -p public/uploads/videos
   ```

5. **Start development server**
   ```bash
   npm run dev
   ```

## Getting Gemini API Key

1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Sign in with your Google account
3. Create a new API key
4. Copy the key and add it to your `.env.local` file

## Testing the Application

1. **Create an Athlete account**
   - Go to `/auth/signup`
   - Select "Athlete" role
   - Complete registration

2. **Upload a video**
   - Go to `/athlete/upload`
   - Upload any video file
   - Wait for AI analysis

3. **Create a Coach account**
   - Sign up as a Coach
   - Add athletes to your roster
   - Generate training plans

## Demo Data

The application includes mock data for demonstration:
- Sample video analyses with scores and feedback
- Example training plans
- Mock performance metrics

## Troubleshooting

### Common Issues

1. **Database errors**
   - Run `npx prisma db push` again
   - Check if `.env.local` exists

2. **File upload issues**
   - Ensure `public/uploads/videos` directory exists
   - Check file size limits (100MB max)

3. **AI analysis not working**
   - Verify Gemini API key is correct
   - Check API quota limits

4. **Authentication issues**
   - Clear browser cookies
   - Check NEXTAUTH_SECRET is set

### Development Tips

- Use `npx prisma studio` to view database
- Check browser console for errors
- Use `npm run lint` to check code quality

## Production Deployment

For production deployment:

1. Use PostgreSQL instead of SQLite
2. Set up proper file storage (AWS S3)
3. Configure production environment variables
4. Use a process manager (PM2)
5. Set up SSL certificates
6. Configure proper logging

## Support

If you encounter issues:
1. Check the console for error messages
2. Verify all environment variables are set
3. Ensure all dependencies are installed
4. Create an issue in the repository
