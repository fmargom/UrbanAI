# UrbanAI — Smart Community & Urban Garden Assistant

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Neo4j](https://img.shields.io/badge/Neo4j-GraphDB-green.svg)](https://neo4j.com/)
[![Ollama](https://img.shields.io/badge/LLMs-Ollama-orange.svg)](https://ollama.ai/)
[![Telegram Bot](https://img.shields.io/badge/Telegram-Bot-blue.svg)](https://core.telegram.org/bots)

**UrbanAI** is an AI-powered assistant developed during the **Samsung Innovation Campus (2025)** in collaboration with **Agro4Data** to simplify the day-to-day management of urban communities, such as community gardens.

Instead of forcing members to learn new project-management tools, UrbanAI lets them communicate naturally through **Telegram text or voice messages** and automatically turns those conversations into **structured tasks, role assignments, and alerts**.

> **Note on Source Code:** This repository does not include the source code due to confidentiality agreements with **Agro4Data**. Instead, it presents the project overview, architecture, and presentation deck ([`UrbanAI.pdf`](./UrbanAI.pdf)) to document the system design and engineering work behind it.

---

## 🎯 The Problem & What UrbanAI Does

Managing a shared community space (like an urban garden) usually happens in busy group chats where important requests—such as *"there might be a leak in the irrigation system"* or *"someone needs to check the compost bin"*—get buried under casual conversation.

**UrbanAI solves this by acting as a smart, behind-the-scenes coordinator:**
1. **Listens naturally:** Members send a quick text or voice note in Telegram.
2. **Filters out noise:** A lightweight Machine Learning model separates casual chat from actionable updates.
3. **Extracts tasks & alerts:** A local Large Language Model (LLM) identifies what needs to be done, who should do it, and whether there is an urgent alert.
4. **Enriches with real-world context:** Automatically attaches location and weather information to give members useful context.
5. **Keeps everything connected:** Stores tasks, alerts, members, and resources in a graph database so the community stays organized.

---

## 🧠 What This Project Demonstrates (For Recruiters)

This project reflects my approach to building **practical, end-to-end Applied AI systems**:

- **End-to-End Product Thinking:** Designed a complete workflow from the user interface (Telegram) all the way to AI processing, external APIs, and structured data storage.
- **Cost & Efficiency Awareness:** Rather than sending every message directly to an expensive LLM, I integrated a fast **Random Forest** filter (**94% accuracy** in internal tests) to screen out irrelevant messages first—reducing latency and compute usage.
- **Privacy & Local AI Deployment:** Used **Ollama** with **Gemma** models to run language understanding locally, avoiding external API lock-in and keeping community data private.
- **Multimodal & External API Integration:** Combined speech-to-text (**Whisper**), cloud storage (**Supabase**), geolocation (**OpenStreetMap**), and live weather data (**WeatherAPI**) into a single seamless user experience.
- **Industry Collaboration:** Built in a team setting alongside an external partner (**Agro4Data**), translating real-world agricultural/community needs into a working technical architecture.

---

## 🛠️ Tech Stack

| Area | Technologies Used | Purpose in UrbanAI |
|---|---|---|
| **Core Language** | `Python` | End-to-end orchestration pipeline (`PipelineHuerto`) and bot logic |
| **User Interface** | `Telegram Bot API` | Accessible text and voice interface with instant summaries |
| **Speech-to-Text** | `Whisper` | Automatic transcription of community voice notes |
| **Machine Learning** | `Scikit-learn (Random Forest)` | Filters out non-actionable messages (94% accuracy) |
| **Generative AI / NLP** | `Ollama` · `Gemma` | Extracts structured tasks, roles, and alerts, and generates database queries |
| **Database & Storage** | `Neo4j` · `Supabase` | Graph database for community relationships; cloud storage for audio history |
| **External APIs** | `OpenStreetMap` · `WeatherAPI` | Enriches reports with location and weather context |

---

## 🔄 How It Works (High-Level Flow)

<img width="2740" height="1047" alt="UrbanAI Data Flow Architecture" src="https://github.com/user-attachments/assets/06bb51a2-3745-4cf4-b4a1-3c9e51a206ba" />

1. **User Input (Telegram):** A member sends a text or voice message. Voice notes are transcribed with *Whisper* and saved in *Supabase* for future model improvements.
2. **Relevance Filtering (ML):** A *Random Forest* classifier checks whether the message contains useful community information before passing it forward.
3. **Information Extraction (LLM):** A local *Gemma* model reads relevant messages and turns them into structured **tasks** (e.g., *"Check compost bin — Role: Farmer"*) and **alerts** (e.g., *"Possible irrigation leak"*).
4. **Graph Storage (Neo4j):** The central `PipelineHuerto` coordinator saves the results into *Neo4j*, connecting **Members, Communities, Materials, Specializations, Tasks, and Alerts**, with optional CSV export for historical tracking.
5. **Instant Feedback:** The bot replies to the user with a clean summary of detected tasks and alerts, enriched with location (*OpenStreetMap*) and weather (*WeatherAPI*) data.

---

## 🚀 Future Roadmap

- Cloud-based batch processing of historical audio recordings with *Whisper*.
- Adding **vector search** for semantic lookup across past community reports and knowledge.
- Introducing **autonomous agents** to help coordinate shared tools, schedules, and resources.

---

## 👥 Team & Author

Developed during **Samsung Innovation Campus · 2025** by:
- **Fernando Martínez Gómez** — [GitHub](https://github.com/fmargom) · [LinkedIn](https://www.linkedin.com/in/fmargom/) · [Email](mailto:fermago2005@gmail.com)
- **Nouh Khouyi Etbar**
- **Imad Rifai**
