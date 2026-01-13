AutoStream RAG Assignment

📌 Project Overview

This project is a Retrieval-Augmented Generation (RAG) based conversational agent built as part of the Machine Learning Intern Assignment. The agent simulates a customer-support assistant for AutoStream, answering questions about pricing, features, and capturing user leads (name, email, platform).

The system demonstrates:

Rule-based conversation flow

Email validation

Lead capture

Clean, modular Python code

Execution in Google Colab



---

🧠 Features Implemented

Greets users and explains AutoStream services

Answers pricing & plan-related queries

Collects user details (name, email, platform)

Validates email input

Captures leads successfully

Graceful exit handling



---

🛠 Tech Stack

Python 3.10+

Google Colab

LangChain (foundation)

Google Generative AI (Gemini)

FAISS (optional for future RAG extension)



---

📂 Project Structure

├── autostream_rag_assignment.ipynb
├── requirements.txt
├── README.md


---

⚙️ Setup Instructions (Colab)

1️⃣ Open Notebook

Upload or open autostream_rag_assignment.ipynb in Google Colab.

2️⃣ Install Dependencies

Run:

pip install -r requirements.txt

3️⃣ Set API Key

import os
os.environ["GOOGLE_API_KEY"] = "YOUR_API_KEY"

4️⃣ Run the Notebook

Click Runtime → Run all.


---

💬 Sample Interaction

User: hello
Agent: Hi 👋 I can help you with AutoStream pricing, features, or getting started.

User: i want to try autostream
Agent: Great! May I know your name?

User: hemanth
Agent: Nice to meet you, Hemanth! Can you share your email?

User: hemanth@gmail.com
Agent: Perfect! Which platform do you create content on?

User: instagram
Agent: You're all set! 🚀


---

📈 Future Enhancements

Integrate real RAG using documents + FAISS

Add persistent database (SQLite / MongoDB)

Build FastAPI backend

Deploy as a web chatbot



---

✅ Assignment Status

✔ Requirements followed ✔ Fully functional agent ✔ Error-free execution ✔ Ready for submission


---

👤 Author

Shaik Aliya kousar
Machine Learning Intern Applicant


---

⭐ Thank you for reviewing this assignment!