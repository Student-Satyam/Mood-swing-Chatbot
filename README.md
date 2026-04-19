# 🧠 Mood Swing Chatbot

An AI-powered chatbot that changes its tone and responses based on the **user-selected mood**.

Users can choose between different moods like:
- 😊 Happy  
- 😢 Sad  
- 😡 Angry  

The chatbot then adapts its responses according to the selected mood, making conversations more human-like and emotionally aware.

Built using **Streamlit + LangChain + Mistral AI**.

---

## 🚀 Features

- 🎭 Mood selector (Happy / Sad / Angry)
- 🧠 Emotion-based AI responses
- 💬 Chatbot changes tone based on selected mood
- ⚡ Real-time interactive chat UI using Streamlit
- 🤖 Powered by Mistral AI via LangChain
- 🔐 Secure API key handling using `.env`

---

## 🎯 How it works

1. User selects a mood (Happy, Sad, Angry)
2. The chatbot reads the selected mood
3. The prompt is adjusted based on mood
4. AI generates responses in that emotional tone

---

## 🛠️ Tech Stack

- Python  
- Streamlit  
- LangChain  
- Mistral AI  
- python-dotenv  

---

## 📁 Project Structure


MOOD SWING CHATBOT/
│── app.py # Streamlit frontend
│── chatbot.py # chatbot logic
│── requirements.txt # dependencies
│── .gitignore
│── README.md


---

## ⚙️ Installation

### 1. Clone the repository
```bash
git clone https://github.com/Student-Satyam/Mood-swing-Chatbot.git
cd Mood-swing-Chatbot
2. Create virtual environment
python -m venv venv
venv\Scripts\activate   # Windows
3. Install dependencies
pip install -r requirements.txt
🔑 Environment Variables

Create a .env file in the root folder:

MISTRAL_API_KEY=your_api_key_here
▶️ Run the App
streamlit run app.py
🌐 Deployment

Deploy easily using Streamlit Cloud:

Push code to GitHub
Go to Streamlit Cloud
Select repository
Set app.py as main file
Add API key in Secrets
💡 Future Improvements
🗣️ Voice-based chatbot
📊 Mood tracking graph
🧠 Memory-based conversations
🌍 Multi-language support
👨‍💻 Author

Made with ❤️ by Satyam Singh
