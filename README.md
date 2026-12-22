# SentinAI 🛡️

**Autonomous Multi-Agent Elderly Care System**

SentinAI is a caregiver dashboard that watches CCTV footage of an elderly person at home, recognises what they are doing (sleeping, reading, chatting, or falling), and uses Google Gemini to decide what action to take. When a fall is detected, it creates an urgent alert message for the family.

\---

## 💡 The Problem

Many senior citizens live alone or are left alone for long periods. When something goes wrong, such as a fall, nobody may know for hours. Caregivers can't watch CCTV all day.

## ✅ Our Solution

SentinAI acts as an AI agent that "patrols" the cameras for the caregiver:

1. **Vision Agent** looks at the CCTV feed and identifies the person's behaviour.
2. The detected event is sent to our **backend on Google Cloud Run**.
3. **Gemini 2.5 Flash** reasons about the event and decides on a response.
4. The **caregiver dashboard** updates instantly with the status (🟢 Safe / 🔴 Critical), notification history and a recommendation.

\---

## ✨ Features

* 🤖 **Agent Patrol**: checks CCTV scenes and analyses behaviour
* 🚦 **Live status indicator**: Green (safe) or Red (critical: fall)
* 🧠 **Gemini reasoning**: writes an urgent family alert for falls and a daily log for normal activities
* 🔔 **Notification history**: latest events with timestamps
* 💡 **Care recommendations**: suggestion for each situation
* 🚨 **Action Center**: one-click "Call Ambulance" button (simulated)

\---

## 🏗️ Architecture

```
 CCTV video ──► Vision Agent ──► FastAPI backend ──► Gemini 2.5 Flash
 (app.py /       (detects event)   (Google Cloud Run)     (decides action)
  camera.py)                                   │
                                               ▼
                          Streamlit caregiver dashboard (app.py)
```

\---

## 🛠️ Tech Stack

|Part|Technology|
|-|-|
|Dashboard|Streamlit, custom CSS|
|Backend API|FastAPI, Uvicorn, Pydantic|
|AI reasoning|Google Gemini 2.5 Flash (`google-genai`)|
|Deployment|Docker, Google Cloud Run|
|Video|OpenCV (`camera.py`)|

\---

## 📁 Project Structure

```
HACKTHGTG/
├── app.py              # Streamlit caregiver dashboard
├── camera.py           # OpenCV CCTV playback demo (press 'j' to send a fall alert)
├── style.css           # Dashboard styling
├── \\\*.mp4               # Demo CCTV clips (sleeping, reading, chatting, fall)
└── backend/
    ├── main.py         # FastAPI API that calls Gemini
    ├── check.py        # Checks that the Gemini API key works
    ├── requirements.txt
    └── Dockerfile      # For deploying to Cloud Run
```

\---

## 🚀 How to Run

### 1\. Clone the repo

```bash
git clone https://github.com/Danishfrhn0408/HACKTHGTG.git
cd HACKTHGTG
```

### 2\. Install the libraries

```bash
python -m pip install -r backend/requirements.txt
python -m pip install opencv-python
```

### 3\. Run the dashboard

```bash
python -m streamlit run app.py
```

Click **🔄 INITIATE AGENT PATROL** to run a scenario.

### 4\. (Optional) Run the backend locally

Create `backend/.env` with your own Gemini API key:

```
GEMINI\\\_API\\\_KEY=your\\\_key\\\_here
```

Then:

```bash
cd backend
python -m uvicorn main:app --port 8080
```

> ⚠️ Never commit the `.env` file. It is already listed in `.gitignore`.

\---

## 📌 Current Status (Hackathon Prototype)

* In this demo, the dashboard picks a CCTV scenario at random and uses pre-labelled events. A real vision model (e.g. YOLOv8) is the next step.
* The "Call Ambulance" button is a simulation and does not contact real emergency services.
* Gemini's message is shown on the dashboard. Sending it to WhatsApp is planned.

## 🔭 Future Work

* Real-time fall detection with a trained vision model
* WhatsApp or SMS alerts to family members
* Support for several cameras and rooms
* Health trends over time (sleep, activity)

\---

## 👥 Team

* Danish
* *Farah Alisa*
* *Anees*
* *Farahdina*

