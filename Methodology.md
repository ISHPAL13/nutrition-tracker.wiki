Step-by-Step Working of System
The user opens the application dashboard.
The user chooses to log a meal either manually or through a photo.
If the user uploads a meal image, the frontend sends the image to the backend.
The backend forwards the image to Gemini for meal analysis.
Gemini returns an estimated meal name, calories, oil usage, and cooking method.
The frontend auto-fills the meal form with these estimated values.
The user reviews the values and saves the meal.
The backend stores the meal in SQLite.
The dashboard and history pages display the stored meal information.
The user can also open the AI assistant and ask text or voice-based diet questions.
Algorithms / Logic Used
Rule-based form validation
Numeric estimate extraction from AI responses
Image-to-text structured meal analysis using Gemini
WebSocket-based live assistant communication