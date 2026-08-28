# AI Interview Platform

An intelligent interview preparation platform that uses AI to conduct mock interviews based on job descriptions and candidate resumes. The platform features real-time speech-to-text capabilities and AI-generated feedback.

## Features

- **AI-Powered Question Generation**: Generates interview questions based on job title, description, and resume
- **Speech-to-Text**: Built-in voice recognition for answering interview questions
- **Interactive Interview Flow**: Navigate through questions with the ability to skip questions
- **Performance Report**: AI-generated feedback and analysis after completing the interview
- **Session Management**: Track interview sessions and maintain interview state
- **Dockerized Setup**: Easy deployment with Docker and Docker Compose

## Tech Stack

### Frontend
- **React 19** - UI framework
- **Axios** - HTTP client
- **Web Speech API** - Speech-to-text functionality
- **CSS3** - Styling

### Backend
- **FastAPI** - Python web framework
- **Python 3.13+** - Runtime
- **AI Services**:
  - Google Generative AI
  - Groq
  - OpenAI (via API key)
- **PyPDF2** - Resume parsing
- **Uvicorn** - ASGI server

### Infrastructure
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

## Project Structure

```
ai_interview_platform/
├── docker-compose.yml              # Docker Compose configuration
├── ai_interview_frontend/           # React frontend application
│   ├── src/
│   │   ├── components/             # React components (Interview, Report, StartInterview)
│   │   ├── pages/                  # Page components
│   │   ├── services/               # API service calls
│   │   ├── hooks/                  # Custom React hooks (useSpeechToText)
│   │   ├── assets/                 # CSS and images
│   │   └── util/                   # Utilities (audio, constants)
│   └── package.json
├── Ai_interview_service/           # FastAPI backend
│   ├── main.py                     # Application entry point
│   ├── routers/                    # API endpoints
│   ├── services/                   # Business logic (AI service, interview service)
│   ├── models/                     # Data models
│   ├── request_model/              # Request DTOs
│   ├── response_model/             # Response DTOs
│   ├── store/                      # Data storage (session store)
│   ├── util/                       # Utilities (file handling)
│   └── pyproject.toml
```

## Getting Started

### Prerequisites

- Docker and Docker Compose installed
- OpenAI API key (or alternative AI service credentials)
- Python 3.13+ (if running without Docker)
- Node.js 16+ (if running frontend without Docker)

### Installation & Setup

#### Using Docker Compose (Recommended)

1. Clone the repository
```bash
cd ai_interview_platform
```

2. Create a `.env` file in the project root:
```env
OPENAI_API_KEY=your_openai_api_key_here
```

3. Build and start the containers:
```bash
docker-compose up --build
```

The application will be available at:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs

#### Manual Setup (Development)

**Backend Setup:**
```bash
cd Ai_interview_service
pip install -r requirements.txt
export OPENAI_API_KEY=your_api_key
uvicorn main:app --reload
```

**Frontend Setup:**
```bash
cd ai_interview_frontend
npm install
npm start
```

## API Endpoints

### Generate Interview Questions
```
POST /interview/generate-question
```
**Parameters:**
- `job_title` (form): Position title
- `job_description` (form): Job description
- `resume` (file): PDF resume file

**Response:**
```json
{
  "session_id": "uuid-string"
}
```

### Start Interview
```
GET /interview/start/{session_id}
```
**Response:**
```json
{
  "introText": "Interview introduction...",
  "firstQuestion": "First interview question..."
}
```

### Submit Answer
```
POST /interview/answer
```
**Request Body:**
```json
{
  "session_id": "uuid-string",
  "answer": "User's answer text",
  "skip": false
}
```

### Generate Report
```
GET /interview/report/{session_id}
```
**Response:**
```json
{
  "session_id": "uuid-string",
  "report": "AI-generated feedback and analysis..."
}
```

## Usage Flow

1. **Start Interview**: Upload resume and enter job details
2. **Question Generation**: AI generates contextual interview questions
3. **Conduct Interview**: Answer questions via text or speech-to-text
4. **Skip Option**: Skip questions you want to come back to
5. **Generate Report**: Receive AI-generated feedback on your performance

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_key_here      # OpenAI API key
```

### Backend Configuration

The backend can be configured through environment variables in `docker-compose.yml`:
- `OPENAI_API_KEY` - API key for AI services

## Development

### Frontend Development

```bash
cd ai_interview_frontend
npm start
```

Runs on http://localhost:3000 with hot reload enabled.

### Backend Development

```bash
cd Ai_interview_service
uvicorn main:app --reload
```

Runs on http://localhost:8000 with auto-reload enabled.

### Testing

**Frontend Tests:**
```bash
cd ai_interview_frontend
npm test
```

## Docker Deployment

The project includes Dockerfiles for both frontend and backend:

### Build Individual Images

**Backend:**
```bash
docker build -t ai-interview-backend:latest ./Ai_interview_service
docker run -p 8000:8000 -e OPENAI_API_KEY=your_key ai-interview-backend:latest
```

**Frontend:**
```bash
docker build -t ai-interview-frontend:latest ./ai_interview_frontend
docker run -p 3000:3000 ai-interview-frontend:latest
```

### Docker Compose

```bash
docker-compose up --build
```

Services communicate through the `interview-network` bridge network.

## Key Features Explained

### Speech-to-Text
The frontend includes a custom `useSpeechToText` hook that leverages the Web Speech API for real-time voice recognition during interviews.

### Session Management
Interviews are tracked using unique session IDs, allowing users to:
- Resume interrupted interviews
- Save their progress
- Access interview history

### AI-Powered Feedback
The backend uses AI services to:
- Generate contextual interview questions
- Provide performance analysis
- Create personalized feedback reports

## Troubleshooting

### Port Already in Use
If ports 3000 or 8000 are already in use:
```bash
# Change ports in docker-compose.yml
# Or kill existing processes
lsof -ti:3000 | xargs kill -9
lsof -ti:8000 | xargs kill -9
```

### API Key Issues
Ensure your `OPENAI_API_KEY` is correctly set:
```bash
# Verify in docker-compose.yml or .env
echo $OPENAI_API_KEY
```

### Resume Upload Failures
Ensure resume is in PDF format and not corrupted. Maximum file size should be validated in production.

## Future Enhancements

- [ ] Database integration for persistent session storage
- [ ] Multiple AI provider support
- [ ] Video recording of interviews
- [ ] Performance analytics dashboard
- [ ] Interview difficulty levels
- [ ] Follow-up question support
- [ ] Proctored interview mode

## License

This project is proprietary and intended for internal use.

## Support

For issues, questions, or contributions, please contact the development team.
