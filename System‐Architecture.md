Explanation of Architecture
The user interacts with a mobile-friendly frontend built using HTML, CSS, and JavaScript. The frontend sends requests to a Node.js and Express backend. The backend handles meal storage, image analysis requests, AI assistant requests, and WebSocket-based voice interactions. Meal records are stored in SQLite. AI-powered features such as photo analysis, assistant chat, and live voice functionality are powered by Gemini APIs.

Modules / Components Description
Dashboard Module: Displays calories, oil intake, recent meals, and navigation.
Meal Logging Module: Allows manual entry and photo-based meal analysis.
Photo AI Module: Sends meal images to Gemini for calorie and oil estimation.
AI Assistant Module: Supports text and voice-based interaction.
History Module: Displays previously logged meals.
Database Module: Stores meal information locally using SQLite.