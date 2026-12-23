SmartATS – AI Resume Analyzer & ATS Optimizer

Project Overview

SmartATS is an AI-powered Resume Analyzer and ATS Optimizer that helps job seekers evaluate their resumes against specific job descriptions.

It analyzes resumes, identifies matching and missing skills, estimates ATS compatibility scores, and suggests improvements to create professional, ATS-friendly resumes.

Key Features

- Resume Upload (PDF and DOCX)
- Job Description Analysis
- Job Description URL Support
- ATS Compatibility Score
- Resume vs Job Description Comparison
- Missing Skills Detection
- Technical and Soft Skills Analysis
- AI-Powered Resume Improvement
- User-Controlled Skill Selection
- Resume Preview and Editing
- ATS-Friendly Resume Generation
- PDF and DOCX Export

Technology Stack

Frontend

- React.js
- TypeScript
- Tailwind CSS

Backend

- Python
- FastAPI
- REST APIs
- JWT Authentication

Database

- PostgreSQL
- SQLAlchemy
- Alembic

AI & NLP

- Large Language Models (LLMs)
- Natural Language Processing
- Semantic Skill Matching

Project Structure

SmartATS/
├── frontend/
├── backend/
├── database/
├── README.md
├── .gitignore
└── .env.example

Application Workflow

1. Upload your resume.
2. Enter a job description or URL.
3. Analyze resume and job requirements.
4. Generate an estimated ATS compatibility report.
5. Identify matching and missing skills.
6. Verify suggested skills.
7. Select improvements manually.
8. Preview the updated resume.
9. Download the optimized resume.

Important Feature

SmartATS follows a user-controlled resume improvement approach.

It never automatically adds skills, qualifications, certifications, or work experience without user verification and approval.

Installation and Setup

Frontend

cd frontend
npm install
npm run dev

Backend

cd backend
python -m venv venv
pip install -r requirements.txt

Start the backend using:

uvicorn app.main:app --reload

Adjust the backend command if your main application file has a different location.

Environment Variables

Create a ".env" file for local development and configure:

- DATABASE_URL
- JWT_SECRET
- AI_API_KEY
- FRONTEND_URL

Never upload your actual ".env" file or secret credentials to GitHub.

Deployment

Planned cloud deployment:

- Frontend: Vercel
- Backend: Render
- Database: PostgreSQL (Render or Supabase)

Project Status

Development in progress.

Author

Kasi

Computer Science and Engineering Student

GitHub: https://github.com/kasi-2006-bit

License

This project is developed for educational and learning purposes.
