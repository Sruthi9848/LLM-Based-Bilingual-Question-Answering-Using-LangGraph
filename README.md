# 🌐 Multilingual Question Answering System Using LangGraph Subgraphs and LLMs

## 📌 Project Overview

This project demonstrates a **Multilingual AI Question Answering System** developed using Python, LangGraph, and Large Language Models (LLMs).

The system accepts a user query, generates an answer in English using an LLM, and translates the generated response into Hindi using a reusable subgraph.

The project demonstrates how LangGraph subgraphs can be used to build modular, structured, and reusable AI workflows.

## 🎯 Problem Statement

Language barriers can make it difficult for users to access and understand AI-generated information. Many users prefer receiving information in their native or familiar language.

The objective of this project is to develop an AI-powered question-answering system that generates responses in English and translates them into Hindi using LangGraph subgraphs, making information more accessible to multilingual users.

## 🎯 Project Objectives

- Generate AI-powered answers based on user queries.
- Provide responses in English and Hindi.
- Implement reusable subgraphs using LangGraph.
- Understand StateGraph, nodes, and edges.
- Explore workflow orchestration and state management.
- Integrate Large Language Models into AI applications.

## 🛠️ Technologies Used

- **Python** – Programming language.
- **LangChain** – Framework for integrating LLMs.
- **LangGraph** – Workflow orchestration and subgraph implementation.
- **Groq API** – LLM integration.
- **GPT-OSS-120B** – Language model used in the project.

## 🏗️ Project Architecture

The project consists of two major components:

### 1. Main Graph
- Accepts the user query.
- Generates an answer in English.
- Passes the generated answer to the translation subgraph.

### 2. Translation Subgraph
- Receives the English response.
- Processes the translation prompt.
- Generates the Hindi translation.
- Returns the translated response to the main graph.

## ⚙️ Implementation Workflow

1. Import the required Python libraries.
2. Configure the Groq API and initialize the LLM.
3. Define the state for the translation subgraph.
4. Create the Hindi translation node.
5. Build and compile the translation subgraph.
6. Define the main graph state.
7. Create the English answer generation node.
8. Integrate the translation subgraph into the main graph.
9. Define graph nodes and edges.
10. Compile and execute the complete workflow.
11. Display the English and Hindi responses.

## 📂 Project Structure

```text
Multilingual-QA-LangGraph/
│
├── SubGraphs.ipynb
│
└── README.md
```

## 💻 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd Multilingual-QA-LangGraph
```

### Step 3: Install Required Libraries

```bash
pip install langchain langgraph langchain-groq python-dotenv
```

### Step 4: Configure API Key

Create a `.env` file and add your Groq API key:

```env
GROQ_API_KEY=your_api_key_here
```

**Note:** Never upload your actual API key or `.env` file to GitHub.

### Step 5: Run the Notebook

Open `SubGraphs.ipynb` using Jupyter Notebook or JupyterLab and execute the cells sequentially.

## 📤 Expected Output

**User Query:**

What is Artificial Intelligence?

**English Response:**

Artificial Intelligence is a technology that enables machines to perform tasks that typically require human intelligence, such as learning, reasoning, and problem-solving.

**Hindi Response:**

कृत्रिम बुद्धिमत्ता एक ऐसी तकनीक है जो मशीनों को सीखने, तर्क करने और समस्याओं को हल करने जैसे कार्य करने में सक्षम बनाती है।

## 🌟 Key Benefits

- Multilingual communication.
- Reusable subgraph architecture.
- Modular workflow design.
- Efficient LLM integration.
- Better workflow organization.
- Easy maintenance and scalability.

## 🌍 Applications

- Multilingual AI chatbots.
- Educational assistance systems.
- Language learning applications.
- AI-powered customer support.
- Digital communication platforms.

## 🚀 Future Enhancements

- Support additional regional and international languages.
- Integrate voice-based interactions.
- Develop a web application using Streamlit.
- Improve translation quality.
- Add conversation memory.
- Implement user feedback mechanisms.
- Introduce error handling and response validation.

## 📌 Conclusion

This project provides practical experience in building multilingual AI applications using LangGraph and Large Language Models.

By integrating a reusable translation subgraph into the main graph, the system demonstrates modular workflow design, state management, and LLM orchestration.

The project also highlights how Generative AI can help reduce language barriers and make information more accessible.

## 👩‍💻 Author

**Sruthi Aluvala**

Aspiring Data Analyst | Data Science & Generative AI Enthusiast

**Skills:** Python | SQL | Power BI | Machine Learning | Generative AI | LangChain | LangGraph

---

⭐ If you find this project useful, consider giving this repository a star!
