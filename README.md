# PlaceReady – AI-Enabled Placement Preparation & Readiness Assessment Platform

<p align="center">

**An AI-powered platform to prepare students for campus placements through aptitude practice, coding assessments, resume analysis, and AI-based mock interviews.**

</p>

---

## 📌 About the Project

**PlaceReady** is an AI-enabled integrated placement preparation platform developed to help students assess and improve their placement readiness through a single application.

Students often use multiple platforms for aptitude tests, coding practice, resume evaluation, and interview preparation. PlaceReady brings these activities together and provides a consolidated readiness report based on individual performance.

The platform combines web development, Artificial Intelligence, Machine Learning, Natural Language Processing, and Computer Vision to create an integrated student preparation experience.

## 🎯 Key Features

### 1. User Authentication
- User registration and login.
- JWT-based authentication.
- Protected routes and APIs.
- Password hashing using Werkzeug.

### 2. Resume Analysis
- Upload PDF resumes.
- Extract resume text using `pdfplumber`.
- Identify technical skills using keyword matching.
- Display extracted skills and resume information.

### 3. Aptitude Assessment
- Multiple-choice aptitude questions.
- Different assessment categories:
  - Quantitative Aptitude
  - Logical Reasoning
  - Verbal Ability
  - Technical Knowledge
- Automatic answer evaluation.
- Category-wise performance breakdown.

### 4. Coding Practice
- Practice programming problems.
- Python code submission.
- Execute submissions against predefined test cases.
- Calculate scores based on passed test cases.
- Store coding attempts and results.

### 5. AI-Based Mock Interview
- Role-based interview preparation.
- Job-description-based interview sessions.
- Voice-based answer submission.
- Speech-to-text conversion using Faster-Whisper.
- Semantic answer evaluation using Sentence-BERT.
- Interview feedback and performance analysis.

### 6. Interview Integrity Monitoring
- Camera-based monitoring during interview sessions.
- Face landmark detection using MediaPipe.
- Gaze-direction estimation.
- Recording selected integrity events.
- Integrity score calculation.

### 7. Facial Expression Recognition
- Deep-learning-based facial-expression classification experiment.
- MobileNetV2 transfer learning.
- Seven expression categories:
  - Anger
  - Contempt
  - Disgust
  - Fear
  - Happy
  - Sadness
  - Surprise

**Experimental model results:**
- Validation Accuracy: 72%
- Macro F1-Score: 0.58
- Weighted F1-Score: 0.70
- Validation Images: 193

*Note: These are validation results, not independent test-set results. The trained MobileNetV2 model requires explicit integration and verification with the active emotion service.*

### 8. Placement Readiness Report
- Consolidated performance analysis.
- Weighted readiness score.
- Strengths and weaknesses identification.
- Rule-based improvement recommendations.
- Readiness-level classification.

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript, Vite |
| Backend | Python, Flask |
| Database | MongoDB |
| Authentication | JWT, Werkzeug |
| Resume Processing | pdfplumber |
| Speech Recognition | Faster-Whisper |
| NLP | Sentence-Transformers, all-MiniLM-L6-v2 |
| Computer Vision | MediaPipe, OpenCV |
| Deep Learning | TensorFlow, Keras, MobileNetV2 |
| Code Evaluation | Python |
| API Communication | REST API |

---

## 🏗️ System Architecture

PlaceReady follows a client-server architecture.

```text
                 STUDENT
                    |
                    v
          +--------------------+
          |   React Frontend   |
          |   Vite Application|
          +--------------------+
                    |
                    v
          +--------------------+
          |    Flask Backend  |
          |     REST APIs     |
          +--------------------+
                    |
        +-----------+------------+
        |           |            |
        v           v            v
  +----------+ +----------+ +------------+
  | MongoDB  | | AI / NLP | | Computer   |
  | Database | | Services | | Vision     |
  +----------+ +----------+ +------------+
        |           |            |
        +-----------+------------+
                    |
                    v
          +--------------------+
          | Readiness Report   |
          | Score & Feedback   |
          +--------------------+
```

## 📊 Placement Readiness Scoring

PlaceReady calculates the overall placement readiness score using four performance components.

**Scoring Formula:**

\[
R = 0.30A + 0.35C + 0.30I + 0.05P
\]

Where:

- **A:** Average Aptitude Score
- **C:** Coding Score
- **I:** Latest Completed Interview Score
- **P:** Interview Integrity Score
- **R:** Overall Readiness Score

All component scores are measured on a 0–100 scale.

### Readiness Classification

| Score | Readiness Level |
|---|---|
| 80–100 | Placement Ready |
| 60–79 | Almost Ready |
| 40–59 | Developing |
| Below 40 | Beginner |

The platform also identifies:
- Strengths: Components scoring 70 or above.
- Weaknesses: Components scoring below 50.
- Recommendations: Generated using predefined performance thresholds.

---

## 📂 Project Modules

The project is organised into separate application components:

| Module | Description |
|---|---|
| Frontend | React-based user interface |
| Backend | Flask REST API and application logic |
| Database | MongoDB data persistence |
| Resume Analysis | PDF extraction and skill identification |
| Aptitude | MCQ assessments and scoring |
| Coding | Python coding challenges |
| Interview | Voice-based mock interviews |
| Emotion Service | Facial-expression recognition |
| Monitoring | Gaze estimation and integrity events |
| Reporting | Consolidated placement-readiness analysis |

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Node.js and npm
- Python 3.10 or compatible version
- MongoDB
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd PlaceReady
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install the backend dependencies:

```bash
pip install -r requirements.txt
```

Configure the backend environment variables according to your project configuration.

Example:

```env
SECRET_KEY=your_secure_secret_key
MONGO_URI=your_mongodb_connection_string
```

Start the Flask application using the backend's configured entry point.

The supplied development backend uses port `5000`.

### 3. Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Configure the API base URL:

```env
VITE_API_BASE=/api
```

Start the development server:

```bash
npm run dev
```

### 4. Database Setup

Configure MongoDB and provide the database connection string through the backend environment configuration.

MongoDB stores:
- User profiles
- Resume records
- Aptitude attempts
- Coding submissions
- Interview records
- Integrity events
- Readiness reports

**Note:** Exact environment variable names, entry-point filenames, and folder paths should be checked against the corresponding source directories before running the application.

---

## 🔗 API Endpoints

The following endpoints are documented in the project report.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | User authentication |
| GET / PUT | `/api/auth/profile` | Get or update profile |
| POST | `/api/resume/upload` | Upload and analyse resume |
| GET | `/api/aptitude/questions` | Retrieve aptitude questions |
| POST | `/api/aptitude/submit` | Submit aptitude answers |
| GET | `/api/coding/problems` | Retrieve coding problems |
| POST | `/api/coding/submit` | Submit Python code |
| POST | `/api/interview/start` | Start mock interview |
| POST | `/api/interview/{id}/answer` | Submit interview audio |
| POST | `/api/interview/{id}/finish` | Complete interview |
| GET | `/api/report/overall` | Generate readiness report |

*Confirm the deployed API paths and blueprint registration before treating this table as a production API specification.*

---

## 🧠 AI and Machine Learning Implementation

### Speech Recognition
Faster-Whisper converts recorded interview responses into text transcripts.

### Semantic Analysis
Sentence-BERT (`all-MiniLM-L6-v2`) generates sentence embeddings and calculates cosine similarity to estimate:
- Answer similarity.
- Question relevance.

### Facial Expression Classification
MobileNetV2 uses transfer learning with an ImageNet-pretrained feature extractor and a custom seven-class classification head.

### Gaze Estimation
MediaPipe Face Landmarker uses facial and eye landmarks to estimate approximate gaze direction.

---

## ⚠️ Limitations

- Resume analysis currently uses predefined keyword matching rather than advanced skill-proficiency evaluation.
- Coding evaluation currently supports Python submissions.
- Semantic similarity does not guarantee technical correctness.
- Gaze estimation can be affected by lighting, camera position, and head movement.
- Facial-expression classification is experimental and requires further independent evaluation.
- The trained MobileNetV2 model requires integration verification with the active emotion service.
- The local code execution runner requires sandboxing and security hardening before public deployment.
- Readiness scores are intended for student self-assessment, not official recruitment decisions.

---

## 🚀 Future Enhancements

- Advanced AI-based resume evaluation and job-description matching.
- Support for additional programming languages.
- Improved interview feedback using advanced LLM-based evaluation.
- Improved facial-expression recognition with independent test datasets.
- Enhanced interview monitoring and reporting.
- Personalised preparation roadmaps.
- Company-specific placement preparation.
- Performance analytics and progress tracking.
- Secure cloud deployment and scalable infrastructure.

---

## 👥 Project Team

**Project:** PlaceReady – An AI-Enabled Integrated Placement Preparation and Readiness Assessment Platform

**Institution:** Shri Ramdeobaba College of Engineering and Management, Nagpur

**Department:** Computer Science and Engineering (Artificial Intelligence and Machine Learning)

**Academic Year:** 2026–2027

| Team Member | Roll Number | Contribution |
|---|---|---|
| Aryan Joshi | A24 | Frontend Dashboard |
| Gunjan Ajay Pandya | A45 | Coding Module and Company Preparation Module |
| Raj Kochale | A73 | Interview Module |
| Harshad Ikhar | A47 | Aptitude Module |

**Project Guide:** Prof. Piyush Dhule

---

## 📚 References and Acknowledgements

The project uses open-source technologies and research implementations, including:

- React.js
- Flask
- MongoDB
- TensorFlow and Keras
- MobileNetV2
- Sentence-Transformers
- Faster-Whisper
- MediaPipe
- OpenCV
- pdfplumber

We acknowledge the developers, researchers, and open-source communities whose work supported the development of PlaceReady.

---

## 📄 License

This project was developed as an academic major project at Shri Ramdeobaba College of Engineering and Management, Nagpur.

A formal open-source license can be added if the project is intended for public reuse.

---

<p align="center">

**Built with ❤️ by the PlaceReady Team**

*Making Students Placement Ready Through AI.*

</p>
