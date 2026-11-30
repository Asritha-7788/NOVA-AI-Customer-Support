# 🤖 Multimodal AI Customer Support Assistant
### Intelligent Conversational AI with Text, Voice & Sentiment Intelligence

<p align="center">
  <strong>Bringing Human-Like Intelligence to Customer Support.</strong>
</p>

<p align="center">
  <img src="assets/customer-support-banner.png" alt="Multimodal AI Customer Support Assistant Banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Streamlit-Framework-FF4B4B?logo=streamlit&logoColor=white">
  <img src="https://img.shields.io/badge/Google-Gemini-4285F4?logo=google&logoColor=white">
  <img src="https://img.shields.io/badge/NLP-AI%20Powered-purple">
  <img src="https://img.shields.io/badge/Voice-Enabled-success">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen">
</p>

---

## 🌟 Overview

The **Multimodal AI Customer Support Assistant** is an intelligent conversational platform designed to enhance customer support through the integration of Natural Language Processing, Generative AI, sentiment analysis, and voice interaction.

Powered by Google's Gemini API, the application enables users to communicate with an AI assistant through text and voice while analyzing the emotional tone of conversations and maintaining contextual continuity.

Unlike traditional rule-based chatbots, the system combines conversational intelligence with sentiment awareness and multimodal interaction to provide more contextual, responsive, and personalized customer support experiences.

The platform brings together multiple AI capabilities within a unified interactive interface.

## 🎯 Problem Statement

Traditional customer support systems often rely on predefined responses and limited interaction methods. They may struggle to understand customer sentiment, maintain conversational context, or accommodate users who prefer voice-based communication.

This project addresses these limitations by developing an AI-powered support assistant that combines:

- Natural language understanding and generation.
- Context-aware conversational memory.
- Real-time sentiment analysis.
- Speech-to-text and text-to-speech capabilities.
- AI-driven conversational responses.

The objective is to create a more accessible, interactive, and emotionally aware customer support experience.

---

## ✨ Key Features

### 1. 💬 AI-Powered Conversational Chatbot

- Integrates Google's Gemini API for intelligent response generation.
- Understands natural-language customer queries.
- Generates contextually relevant responses.
- Handles multi-turn conversations.
- Provides interactive conversational support.

### 2. 🧠 Conversation Memory & Context Retention

- Maintains conversation history during an active session.
- Uses previous messages to preserve conversational context.
- Enables more coherent multi-turn interactions.
- Supports conversation reset through the clear-conversation functionality.

### 3. ❤️ Sentiment Analysis

- Analyzes the emotional tone of customer messages.
- Identifies sentiment categories such as positive, negative, and neutral.
- Provides sentiment-related insights alongside conversations.
- Helps understand customer experience and potential dissatisfaction.

### 4. 🎙️ Voice Input — Speech-to-Text

- Enables users to communicate through voice.
- Converts spoken input into text.
- Processes transcribed queries through the AI chatbot.
- Provides an alternative to conventional text-based interaction.

### 5. 🔊 Voice Output — Text-to-Speech

- Converts AI-generated responses into speech.
- Enables users to listen to assistant responses.
- Improves accessibility and supports hands-free interaction.

### 6. 📊 Interactive Support Dashboard

- Provides a unified conversational interface.
- Displays conversation history and sentiment information.
- Integrates text and voice interaction capabilities.
- Includes conversation management and settings.

---

## 🖥️ Application Preview

### AI Conversational Interface

<p align="center">
  <img src="assets/chat-interface.png" width="100%" alt="AI Customer Support Chat Interface">
</p>

### Sentiment Analysis Dashboard

<p align="center">
  <img src="assets/sentiment-analysis.png" width="100%" alt="Customer Sentiment Analysis">
</p>

### Voice Interaction Interface

<p align="center">
  <img src="assets/voice-interface.png" width="100%" alt="Voice Input and Output Interface">
</p>

---

## 🧠 System Architecture

The application follows an integrated conversational workflow combining text processing, sentiment analysis, generative AI, and speech-based interaction.

```mermaid
flowchart TD
    A["👤 User Interaction"] --> B{"Input Method"}

    B --> C["Text Input"]
    B --> D["Voice Input"]

    D --> E["Speech-to-Text"]
    E --> F["Transcribed Text"]

    C --> G["Message Processing"]
    F --> G

    G --> H["Sentiment Analysis"]
    G --> I["Conversation History"]

    H --> J["Context Preparation"]
    I --> J

    J --> K["Google Gemini API"]
    K --> L["AI Response Generation"]

    L --> M["Conversational Interface"]
    L --> N["Text-to-Speech"]

    N --> O["🔊 Voice Response"]

    M --> P["Conversation Memory Update"]
```

### Workflow Explanation

| Stage | Description |
|---|---|
| User Input | Accepts customer queries through text or voice. |
| Speech Recognition | Converts voice input into text. |
| Message Processing | Prepares user queries for analysis and response generation. |
| Sentiment Analysis | Evaluates the emotional tone of customer messages. |
| Context Management | Maintains conversation history for contextual responses. |
| AI Response Generation | Uses Gemini to generate natural-language responses. |
| Voice Synthesis | Converts generated responses into speech. |
| User Interaction | Displays text responses and provides voice output. |

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend & Interface | Streamlit |
| Generative AI | Google Gemini API |
| Natural Language Processing | NLP |
| Sentiment Analysis | Python-based sentiment analysis |
| Speech Recognition | Speech-to-Text |
| Voice Generation | Text-to-Speech |
| Conversation Management | Streamlit Session State |
| Development Environment | VS Code |
| Version Control | Git, GitHub |

---

## 📁 Project Structure

```text
multimodal-customer-support/
│
├── app.py
│   └── Main Streamlit application
│
├── chatbot.py
│   └── Gemini-powered conversational logic
│
├── sentiment.py
│   └── Customer sentiment analysis
│
├── voice.py
│   └── Speech-to-text and text-to-speech
│
├── requirements.txt
│   └── Project dependencies
│
├── .env
│   └── API configuration (not committed)
│
├── .gitignore
│   └── Excluded files and configurations
│
├── README.md
│   └── Project documentation
│
└── assets/
    ├── customer-support-banner.png
    ├── chat-interface.png
    ├── sentiment-analysis.png
    └── voice-interface.png
```

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Asritha-7788/multimodal-customer-support.git
```

### 2. Navigate to the Project Directory

```bash
cd multimodal-customer-support
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Gemini API

Obtain a Google Gemini API key and create a `.env` file in the project root.

```env
GEMINI_API_KEY=your_gemini_api_key
```

Keep your API key private and never commit the `.env` file to GitHub.

### 6. Run the Application

```bash
python -m streamlit run app.py
```

Open the local URL displayed in the terminal to interact with the AI Customer Support Assistant.

---

## 💡 Core AI Concepts Implemented

| Concept | Application |
|---|---|
| Generative AI | Produces natural-language customer support responses. |
| Natural Language Processing | Processes and interprets user messages. |
| Sentiment Analysis | Identifies emotional polarity in customer interactions. |
| Conversational Memory | Preserves context across multiple messages. |
| Speech-to-Text | Converts spoken queries into text. |
| Text-to-Speech | Converts AI responses into audible speech. |
| Multimodal Interaction | Combines text and voice communication. |

---

## 🔮 Future Enhancements

- Emotion-aware response generation.
- Retrieval-Augmented Generation (RAG) for knowledge-base-driven support.
- Multilingual conversational support.
- Customer query classification and intelligent routing.
- Persistent conversation storage across sessions.
- Advanced customer analytics and support performance dashboards.
- Integration with external customer relationship management systems.

---

## 👩‍💻 Developer

**Asritha Gunturu**

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Machine Learning

[![GitHub](https://img.shields.io/badge/GitHub-Asritha--7788-black?logo=github)](https://github.com/Asritha-7788)

---

<p align="center">
  <strong>Multimodal AI Customer Support Assistant</strong>
  <br>
  <i>Making Customer Conversations Smarter, More Contextual, and Accessible.</i>
</p>
