# AI-Based Health Video Recommender (FastAPI + YouTube API)

This project is an AI-powered health assistant that takes a user's health concern/keyword and recommends **trusted YouTube medical videos**.  
It uses a **whitelisted set of verified medical channels**, trust scoring, and the YouTube Data API to ensure only reliable and safe recommendations.

---

## 🚀 Features
- FastAPI backend with REST endpoints
- Trusted channel whitelist (WHO, Mayo Clinic, NHS, etc.)
- Score-based filtering for accuracy & reliability
- Fetches videos using YouTube Data API v3
- Clean JSON response with video title, channel, link, and description
- CORS enabled for frontend integration (React / HTML / JS)

---

## 🛠️ Tech Stack
- **Python 3**
- **FastAPI**
- **Uvicorn**
- **YouTube Data API**
- **Pydantic**
- **dotenv**
- **HTTPX / google-api-python-client**

---

## 📁 Project Structure
# Health-video-recommender
