🧳 LangChain Trip Planner — Prompt Templates Demo
A Streamlit app that teaches LangChain Prompt Templates using a practical Trip Planner use case.

📘 Concepts Covered
Single‑turn PromptTemplate

ChatPromptTemplate

Dynamic Variables

Multi‑turn conversation using chat history

⚙️ Setup
bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
🔑 Groq API Setup
Create a .env file:

env
GROQ_API_KEY=your_groq_api_key_here
Run the app:

bash
streamlit run app.py
🖥️ Ollama Setup
Install Ollama, then run:

bash
ollama pull qwen2.5:3b
streamlit run app.py
Select Ollama Local in the sidebar.

Note: qwen2.5:3b is an Ollama local model name.
For Groq, use models available in your Groq Console, such as:

llama-3.3-70b-versatile

llama-3.1-8b-instant

✨ Features
💬 Interactive trip planning interface

🤖 AI‑powered responses using Groq models

🧠 Conversation history maintained throughout the session

⚡ Fast response generation

🎨 Clean and responsive Streamlit UI

🔒 Secure API key management with .env

📄 Markdown‑formatted AI responses

🛠️ Tech Stack
Technology	Purpose
Python	Programming Language
Streamlit	User Interface
LangChain	LLM Framework
Groq API	AI Model Provider
python‑dotenv	Environment Variable Management


📂 Project Structure
text
trip-planner/
│
├── app.py               # Main Streamlit application
├── requirements.txt     # Project dependencies
├── .env                 # API Key (not included)
└── README.md
💡 Example Prompts
Plan a 3‑day trip to Goa

Suggest budget‑friendly hotels in Jaipur

Create an itinerary for Paris with museums

Recommend local food spots in Hyderabad

Plan a solo backpacking trip in Himachal

📈 Future Enhancements
📄 PDF Itinerary Export

🎤 Voice‑based trip planning

🖼️ Image suggestions for destinations

🌐 Web Search Integration

💾 Trip history storage

📥 Export conversations

🌍 Multi‑language support

🔐 User authentication

👨‍💻 Author
Gunja Balaji
📧 Email: gunjabalaji1@gmail.com
🌐 GitHub: github.com/balajigunja  
💼 LinkedIn: linkedin.com/in/gunja-balaji (linkedin.com in Bing)

⭐ Support
If you found this project useful, please consider giving it a ⭐ on GitHub.
It motivates me to build and share more open‑source projects!
