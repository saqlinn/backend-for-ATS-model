# ATS Resume Analyzer – Backend API

A machine learning-powered backend API that analyzes resumes, identifies relevant job roles, extracts skills, evaluates resume strengths and gaps, and generates recommendations to help candidates improve their resumes.

Built with **Python and FastAPI**, this backend processes uploaded resumes and returns structured analysis results that can be integrated with a frontend application.

##  Features

- **Resume Upload:** Supports PDF, DOCX, and DOC resume formats.
- **Text Extraction:** Extracts resume content for further processing.
- **OCR Support:** Attempts OCR extraction for scanned PDFs when standard text extraction is unavailable.
- **Resume Classification:** Identifies suitable professional categories and job roles.
- **Skill Extraction:** Detects technical and professional skills from resume content.
- **Role Matching:** Identifies primary and secondary job roles based on resume information.
- **Resume Scoring:** Provides a structured score breakdown.
- **Skill Gap Analysis:** Highlights missing skills and areas for improvement.
- **Personalized Recommendations:** Generates suggestions to improve resume relevance.
- **Analysis Storage:** Saves analysis information using the database layer.
- **REST API:** Provides endpoints for frontend integration.

##  Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| Uvicorn | ASGI server |
| Machine Learning | Resume classification and analysis |
| PyMuPDF | PDF text extraction |
| python-docx | DOCX text extraction |
| Tesseract OCR | Scanned PDF text extraction (optional) |
| SQLite | Analysis data storage |
| Pydantic | Request and response validation |

##  Project Structure

```text
backend-for-ATS-model/
│
├── data/                   # Dataset and supporting data
├── models/                 # Trained model files
│
├── main.py                 # FastAPI application and API endpoints
├── pipeline.py             # Resume analysis pipeline
├── job_matcher.py          # Job role matching
├── skill_extractor.py      # Skill extraction logic
├── role_taxonomy.py        # Job role classification structure
├── db.py                   # Database operations
│
├── create_dataset.py       # Dataset preparation
├── train_classifier.py     # Model training
│
├── test_api.py             # API tests
├── test_pipeline.py        # Pipeline tests
├── test_different_resumes.py
│
├── requirements.txt        # Python dependencies
├── Procfile                # Deployment configuration
└── runtime.txt             # Python runtime configuration
```

##  Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/saqlinn/backend-for-ATS-model.git
```

### 2. Navigate to the Project Directory

```bash
cd backend-for-ATS-model
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Backend Server

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

##  API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Checks whether the API is running |
| GET | `/health` | Returns API health status |
| POST | `/v1/analyzeResume` | Uploads and analyzes a resume |

### Resume Analysis API

**Endpoint:**
```http
POST /v1/analyzeResume
```

**Content-Type:**
```text
multipart/form-data
```

**Request Parameters:**

| Parameter | Type | Required | Description |
|---|---|---|---|
| file | File | Yes | Resume in PDF, DOCX, or DOC format |
| user_id | String | No | User identifier for associating analysis records |

**Example using cURL:**

```bash
curl -X POST "http://127.0.0.1:8000/v1/analyzeResume" \
  -F "file=@resume.pdf" \
  -F "user_id=user123"
```

### Example Response

```json
{
  "status": "success",
  "category": "Data Science",
  "primary_role": "Data Scientist",
  "stated_job_title": "Data Analyst",
  "secondary_roles": [],
  "skills": {},
  "strong_skills": [],
  "missing_skills": [],
  "score_breakdown": {},
  "recommendations": [],
  "extraction_warnings": [],
  "limitations": []
}
```

*The values above illustrate the response structure; actual results depend on the uploaded resume.*

##  Live Deployment

**Backend API:**  
https://backend-for-ATS-model.onrender.com/

**Health Check:**  
https://backend-for-ATS-model.onrender.com/health

**API Documentation:**  
https://backend-for-ATS-model.onrender.com/docs

##  Testing

Run the project tests using:

```bash
pytest
```

The test suite includes API and resume-analysis pipeline tests.

##  File Handling and Data

- Supported upload formats: PDF, DOCX, and DOC.
- Maximum upload size is configurable through `MAX_UPLOAD_BYTES`.
- Uploaded temporary files are removed after processing.
- Analysis information is saved through the database layer.

Avoid committing personal resumes, database files, credentials, or other sensitive information to the repository.

##  Future Improvements

- Improve classification accuracy across additional job categories.
- Expand the job-role and skill taxonomy.
- Enhance resume scoring and keyword matching.
- Improve recommendations based on job descriptions.
- Add more comprehensive API and model testing.
- Improve scalability and production monitoring.

##  Developer

**Saqlin Mustaq M**

AI/ML Engineer | Python Developer | Data Science

- GitHub: https://github.com/saqlinn
- LinkedIn: https://www.linkedin.com/in/saqlin-mustaq-94021129a/

---

 If you find this project useful, consider giving the repository a star!
