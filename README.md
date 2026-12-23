# 🛡️ SentinAI
### Autonomous Multi-Agent Elderly Care System

**An AI-powered elderly care monitoring system designed to support caregivers through intelligent activity monitoring, event analysis and automated alerts.**

SentinAI is a multi-agent elderly care prototype that combines computer vision, AI reasoning and real-time dashboard monitoring to help caregivers identify potentially critical situations involving elderly individuals living independently.

The system analyses CCTV footage, interprets detected activities using Google Gemini and provides caregivers with situational updates, alerts and recommendations through an interactive dashboard.

---

## 🎯 Problem Statement

Elderly individuals who live alone or spend extended periods without supervision may face safety risks, particularly when experiencing falls or other emergencies.

Traditional CCTV monitoring requires continuous human supervision, making it difficult for caregivers to monitor multiple situations throughout the day.

SentinAI aims to address this challenge through AI-assisted monitoring and intelligent event analysis.

## 💡 Proposed Solution

SentinAI introduces an autonomous monitoring workflow consisting of:

1. **Vision Agent** – Analyses CCTV footage and identifies activities or events.
2. **Backend Processing** – Receives detected events through a FastAPI backend.
3. **AI Reasoning Agent** – Uses Google Gemini 2.5 Flash to interpret events and determine appropriate responses.
4. **Caregiver Dashboard** – Displays safety status, event history, alerts and recommendations.

## ✨ Key Features

- 🤖 **Autonomous Agent Patrol** – Monitors CCTV scenarios and analyses elderly activities.
- 👁️ **Activity Monitoring** – Demonstrates activities such as sleeping, reading, chatting and falling.
- 🚦 **Live Safety Status** – Displays safe and critical status indicators.
- 🧠 **AI-Powered Reasoning** – Uses Gemini 2.5 Flash to generate contextual responses.
- 🔔 **Event Notification History** – Displays detected events with timestamps.
- 💡 **Intelligent Recommendations** – Provides suggested actions based on detected situations.
- 🚨 **Emergency Action Center** – Includes a simulated ambulance call action.

## 🏗️ System Architecture

```text
       CCTV Video Feed
              |
              ▼
         Vision Agent
       (Activity Detection)
              |
              ▼
        FastAPI Backend
       (Event Processing)
              |
              ▼
       Google Gemini 2.5 Flash
         (AI Reasoning)
              |
              ▼
     Streamlit Caregiver Dashboard
              |
       ┌──────┴──────┐
       ▼             ▼
   Safety Status   Event Alerts
       |
       ▼
  Care Recommendations
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend Dashboard | Streamlit, HTML/CSS |
| Backend API | FastAPI, Uvicorn, Pydantic |
| AI Integration | Google Gemini 2.5 Flash |
| Computer Vision | OpenCV |
| AI SDK | Google GenAI |
| Deployment | Docker, Google Cloud Run |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
Autonomous-Multi-Agent-Elderly-Care-System/
│
├── backend/
│   ├── main.py
│   ├── check.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── app.py
├── camera.py
├── style.css
│
├── HACKGTG.mp4
├── baca.mp4
├── berborak.mp4
├── demo_jatuh.mp4
├── demo_makan.mp4
├── demo_sihat.mp4
├── tidur.mp4
│
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later
- Git
- Google Gemini API key (for backend AI integration)

### 1. Clone the Repository

```bash
git clone https://github.com/farahlis2404-collab/Autonomous-Multi-Agent-Elderly-Care-System.git

cd Autonomous-Multi-Agent-Elderly-Care-System
```

### 2. Install Dependencies

```bash
python -m pip install -r backend/requirements.txt

python -m pip install opencv-python
```

### 3. Run the Streamlit Dashboard

```bash
python -m streamlit run app.py
```

Open the local URL displayed in your terminal to access the dashboard.

Click **INITIATE AGENT PATROL** to run a monitoring scenario.

### 4. Configure the Backend (Optional)

Create a `.env` file inside the `backend` directory:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Run the backend:

```bash
cd backend

python -m uvicorn main:app --port 8080
```

**Important:** Keep API keys private. Never commit `.env` files to GitHub.

## 🎬 Demonstration

The repository includes demonstration videos showing different elderly care scenarios, including:

- Sleeping
- Reading
- Chatting
- Falling
- Eating
- General activity monitoring

Refer to the demonstration video files in the repository.

## ⚠️ Project Limitations

This project was developed as a hackathon prototype.

- The current dashboard uses predefined CCTV scenarios and pre-labelled events.
- A fully trained real-time computer vision model is a potential future enhancement.
- The ambulance call feature is simulated and does not contact actual emergency services.
- WhatsApp notification integration is planned but not currently implemented.

This prototype is intended for demonstration and does not replace professional caregiving or emergency response services.

## 🔭 Future Enhancements

- Real-time elderly activity recognition using trained computer vision models.
- Automated WhatsApp or SMS notifications to family members.
- Multi-camera monitoring support.
- Historical activity tracking and analytics.
- Improved AI-based risk assessment and contextual recommendations.

## 👥 Team Members

Developed collaboratively as a hackathon project.

- Danish
- Farah Alisa
- Anees
- Farahdina

## 🔗 Project References

- **Current Repository:** [Autonomous Multi-Agent Elderly Care System](https://github.com/farahlis2404-collab/Autonomous-Multi-Agent-Elderly-Care-System)
- **Original Team Repository:** [HACKTHGTG](https://github.com/Danishfrhn0408/HACKTHGTG)

---

*Built collaboratively with the aim of exploring how Artificial Intelligence can contribute to safer and smarter elderly care.*
