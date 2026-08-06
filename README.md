# Global LMS (lms2)

A full-stack Learning Management System that lets instructors create courses, lessons and quizzes while students enroll, track progress and earn certificates. The project is a monorepo with a Node.js/Express API and a React + TypeScript client.

## Tech Stack

**Backend:** Node.js, Express, MongoDB (Mongoose), JWT authentication, Joi & express-validator, Helmet, CORS, rate limiting, Multer + AWS S3 for uploads, Nodemailer for email.

**Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Radix UI components, React Router, TanStack Query, jsPDF/html2canvas for certificate generation.

## Features

- User authentication with role-based access (admin, instructor, student)
- - Course, lesson and quiz management
  - - Student enrollment and progress tracking
    - - Certificate generation
      - - File uploads (images, videos, PDFs) with local storage in development and S3 storage in production
        - - Email notifications via Nodemailer
          - - Admin dashboard for managing users and content
           
            - ## Getting Started
           
            - ### Backend
            - ```bash
              npm install
              npm run dev
              ```

              ### Frontend
              ```bash
              cd frontend
              npm install
              npm run dev
              ```

              Configure the required environment variables (MongoDB URI, JWT secret, AWS credentials, SMTP settings, etc.) in a local `.env` file before running the app. See `DEPLOYMENT_GUIDE.md`, `MONGODB_ATLAS_SETUP.md` and `S3_BUCKET_SETUP_GUIDE.md` for detailed setup instructions.

              ## Deployment

              The project is configured for a Netlify (frontend) + Render (backend) deployment. See `NETLIFY_RENDER_DEPLOYMENT.md` for step-by-step instructions.

              ## License

              This project is provided as-is for educational purposes.
              
