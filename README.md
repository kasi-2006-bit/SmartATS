SmartATS (Core Build)

A lightweight Applicant Tracking System (ATS) resume scoring API that evaluates resumes against job skills, section structure, and contact details.

Getting Started


Prerequisites

• Python 3.8+
• pip

Installation & Local Setup

1. Install dependencies:bash
pip install -r requirements.txt
Use code with caution.
2. Start the development server:bash
uvicorn app:app --reload
Use code with caution.

	• Application URL: http://localhost:8000
	• Interactive API Docs: http://localhost:8000/docs
3. Run tests:bash
pytest
Use code with caution.

How Scoring Works

The system calculates an estimated compatibility score out of 100 points:
• Job Skills (80 points): Weighted based on skill priority (High: 3, Medium: 2, Low: 1).
• Sections & Contact Details (20 points): Checks for standard resume sections and valid contact information.
Note: The engine only recognizes skills defined in engine.py. This score is an estimate and does not reflect an official employer ATS result.

Known Limitations

• Formatting: Exported files preserve text content only; original document layouts are not retained.
• No OCR: Optical Character Recognition is not supported (scanned documents or image-based PDFs cannot be parsed).

Deployment (Render)

To deploy this application on Render, configure your service with the following commands:
• Build Command:bash
pip install -r requirements.txt
Use code with caution.
• Start Command:bash
uvicorn app:app --host 0.0.0.0 --port $PORT
Use code with caution.
Security Warning: This core build does not include user authentication. Do not treat a public deployment as private account storage.

Roadmap (Not Built Yet)

The following features are planned for future releases:
• [ ] React/TypeScript frontend UI
• [ ] User accounts and JWT authentication
• [ ] PostgreSQL database and scan history
• [ ] LLM-powered resume rewriting
• [ ] Job Description (JD) URL import
• [ ] Grammar and spelling checks
• [ ] Education, experience, and certification matching
• [ ] Resume templates and analytics charts
