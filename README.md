# HNG Stage 1 - Personal API

A simple FastAPI application deployed on a Linux server with Nginx reverse proxy.

## How to Run Locally

1. Clone the repository
2. Create a virtual environment: `python3 -m venv venv`
3. Activate it: `source venv/bin/activate`
4. Install dependencies: `pip install fastapi uvicorn`
5. Run the app: `uvicorn main:app --host 0.0.0.0 --port 8000`

## Endpoints

| Endpoint | Method | Response |
|----------|--------|----------|
| / | GET | `{"message": "API is running"}` |
| /health | GET | `{"message": "healthy"}` |
| /me | GET | `{"name": "Goodnessoladipo", "email": "goodnessoladipo17@gmail.com", "github": "https://github.com/Tifestorm"}` |

## Live Deployment

https://tifestorm.duckdns.org
