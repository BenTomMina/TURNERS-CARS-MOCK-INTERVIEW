# Welcome to **Turners Cars - Mock Interview**

## Overview

A Node.js backend service that powers a mock job interview application using Google Gemini. This application lets a user specify a target job title, then simulate an interview:

- The AI interviewer starts by saying “Tell me about yourself.”

- It will ask at least six follow-up questions based on each user response.

- Questions beyond the first are generated dynamically, not hardcoded.

- At the end, the AI provides feedback on performance and suggestions for improvement.

### Tech Stack

- Node & Express.js
- Google Gemini API
- dotenv for environment config
- CORS middleware for frontend integration

### Future Enhancements

- Integrate frontend UI
- Refine prompt logic with prompt engineering support

### Setup Instruction:

**Clone the repository**

```bash
git clone <repo-url>
cd TURNERS-CARS-MOCK-INTERVIEW/Backend
```

**Install dependencies**

```bash
npm install
```

**Configure environment variables**

1. Copy the example file (.env.example)
2. Edit .env and set your Gemini API key

**Getting started**

```
1. npm run dev - to open the backend
2. conduct the interview through the frontend
```

---

### Contributors

- Benjamin Mina - Frontend Chatbot
- Christine Chen - Backend Server
- Kenneth Sta Maria - Prompt Design

---

<img src="public/READMEimages/mission3.png" alt="meme" width="450"/>
