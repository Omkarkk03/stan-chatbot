# 🤖 Stan-Chatbot
Welcome to the official repository for **STAN** – a friendly, emotionally intelligent chatbot designed for a User Generated Content (UGC) platform. This project was developed as part of the STAN Internship Challenge 2025.

---

## 📌 Features

- ✅ Human-like conversational flow
- 🧠 Memory retention using MongoDB
- 🎭 Emotional tone adaptation (Empathetic, Playful, Neutral)
- 🧍 Identity consistency and pressure handling
- 🔄 Supports both hosted (Gemini) and open-source (Mistral/Ollama) LLMs
- 🖥️ Frontend UI using Streamlit
- 🧪 Testable via both UI and cURL

---

## 🚀 How to Run the Project

### 1. Clone the Repository
```bash
git clone https://github.com/yourname/stan-chatbot.git
cd stan-chatbot
```

### 2. Set Up Python Environment
```bash
python -m venv venv
venv\Scripts\activate   # For Windows
source venv/bin/activate  # For macOS/Linux

pip install -r requirements.txt
```

### 3. Configure API Keys
Create a `.env` file:
```env

GOOGLE_API_KEY=your-gemini-api-key
```

---

## 📦 Folder Structure

```
.
├── app.py                 # Flask backend API
├── chatbot.py             # Prompt construction & response generation
├── memory.py              # MongoDB get/set logic
├── sentiment.py           # (Optional) HuggingFace tone analysis
├── chat_ui.py             # Streamlit frontend
├── requirements.txt       # Python dependencies
├── STAN_Architecture_Document.pdf
├── README.md
```

---

## 💬 Sample cURL Command (Manual Testing)
```bash
curl -X POST http://localhost:5000/chat ^
  -H "Content-Type: application/json" ^
  -d "{"user_id": "rahul123", "message": "Hey Stan! I love anime."}"
```
How to Run the Project:

🏃 Running the Application
🔹 Step 1: Install Requirements
  Make sure your virtual environment is activated, then install dependencies:
  pip install -r requirements.txt

🔹 Step 2: Run the Flask Backend
  This launches the /chat API at http://localhost:5000.
  python app.py
🔹 Step 3: Run the Streamlit UI in another Terminal
  Open a new terminal tab or split pane, then run:
  streamlit run chat_ui.py

✅ This will open a browser window where you can chat with Stan.


---

## 🧪 Test Scenarios

| Feature                             | Status |
|-------------------------------------|--------|
| Long-term memory per user          | ✅     |
| Tone adaptation                    | ✅     |
| Personalization                    | ✅     |
| Identity under pressure            | ✅     |
| Humor/Roast tone                   | ✅     |
| cURL-based testing support         | ✅     |

---

## ✍️ Author

- Name: Omkar K Kulkarni
- Contact: omkarkk09@gmail.com


