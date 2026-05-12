🩺 MediBot AI – Medical Chatbot using Generative AI

📌 Project Overview

MediBot AI is a simple AI-powered medical chatbot built using Generative AI technologies. The chatbot allows users to ask medical-related questions and receive AI-generated responses based on uploaded medical documents and language models.

The project uses:

Python

Flask

LangChain

Hugging Face Embeddings

Pinecone Vector Database

Generative AI / LLMs


This project demonstrates the implementation of Retrieval-Augmented Generation (RAG) for healthcare-related assistance.

🚀 Features

✅ AI-powered medical chatbot  
✅ PDF document processing
✅ Semantic search using vector embeddings
✅ Context-aware responses
✅ Flask web application
✅ Generative AI integration
✅ User-friendly interface

🛠️ Technologies Used

Python - Backend development  
Flask - Web framework  
LangChain - LLM orchestration  
Pinecone - Vector database  
Hugging Face - Embedding model  
HTML/CSS - Frontend UI  
Jupyter Notebook - Experimentation & testing  


⚙️ Installation  

1️⃣ Clone Repository
Bash
git clone <your-github-repo-link>
cd MediBot-AI  
2️⃣ Create Conda Environment
Bash
conda create -n medibot python=3.10 -y
conda activate medibot  
3️⃣ Install Dependencies
Bash
pip install -r requirements.txt  
▶️ Run the Application
Bash
python app.py
Open browser:
Bash
http://127.0.0.1:5000  

🧠 How It Works

Medical PDF documents are loaded

Text is split into chunks

Embeddings are generated using Hugging Face

Embeddings are stored in Pinecone vector database

User query is converted into embeddings

Relevant context is retrieved

LLM generates final AI response


📸 Future Improvements
Voice assistant integration  ,  
Chat history memory    
Authentication system    
Better medical dataset    
Multi-language support    
Advanced RAG pipeline    

⚠️ Disclaimer
This chatbot is for educational and informational purposes only.
It is not intended to provide professional medical diagnosis or treatment.

👩‍💻 Author

Komal Sunil Sonar
BSc IT Graduate | AI/ML Enthusiast
