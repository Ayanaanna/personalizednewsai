# 📰 Personalized News AI

An AI-powered personalized news application that helps users discover relevant news based on their interests. It combines Retrieval-Augmented Generation (RAG), semantic ranking, and Large Language Models (LLMs) to deliver personalized news recommendations and concise summaries.

## 🚀 Project Overview

Reading news online often involves going through numerous articles, many of which may not match a user's interests.

Personalized News AI addresses this problem by retrieving relevant news articles based on user preferences, ranking them by relevance, removing duplicates, and generating concise summaries using Google Gemini.

## ✨ Key Features

- **Personalized Recommendations:** Discover news based on user interests and preferences.
- **News Retrieval:** Fetch news articles using NewsAPI.
- **Vector Database:** Store and retrieve news data using ChromaDB.
- **Semantic Ranking:** Use a CrossEncoder model to rank articles based on relevance.
- **Duplicate Removal:** Eliminate duplicate news articles.
- **AI Summarization:** Generate concise news summaries using Google Gemini.
- **Workflow Orchestration:** Organize the AI pipeline using LangGraph.
- **REST API:** Backend services developed using FastAPI.
- **Interactive Interface:** Frontend developed using React.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | React.js |
| Backend | FastAPI |
| Vector Database | ChromaDB |
| Retrieval and Ranking | CrossEncoder |
| AI / LLM | Google Gemini API |
| Workflow Orchestration | LangGraph |
| News Data Source | NewsAPI |
| Version Control | Git, GitHub |

## 🏗️ System Architecture

The application follows a retrieval and ranking pipeline to provide personalized news recommendations.

```mermaid
flowchart TD
    A["User Preferences"] --> B["React Frontend"]
    B --> C["FastAPI Backend"]
    C --> D["NewsAPI"]
    D --> E["Fetch News Articles"]
    E --> F["ChromaDB"]
    F --> G["Retrieve Relevant Articles"]
    G --> H["CrossEncoder Ranking"]
    H --> I["Remove Duplicates"]
    I --> J["Create Context"]
    J --> K["Google Gemini API"]
    K --> L["Generate News Summaries"]
    L --> B
```

## 🔄 LangGraph Workflow

The AI processing pipeline is organized into different stages using LangGraph.

```text
retrieve_news
      ↓
rank_news
      ↓
create_context
      ↓
summarize_news
```

### Workflow Explanation

1. **Retrieve News:** Fetches news articles based on user preferences.
2. **Rank News:** Uses a CrossEncoder model to evaluate article relevance.
3. **Create Context:** Prepares relevant article information for summarization.
4. **Summarize News:** Uses Google Gemini to generate concise summaries.

## 📁 Project Structure

```text
personalizednewsai/
│
├── backend/
│   ├── app/
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── .gitignore
└── README.md
```


## 🔮 Future Improvements

- Improve recommendation relevance using user feedback.
- Introduce caching to reduce repeated API requests.
- Improve API reliability and error handling.
- Add more evaluation methods for retrieval and summary quality.
- Deploy the application for public access.

## 👩‍💻 Author

**Ayana Soman**

B.Tech – Artificial Intelligence and Data Science

GitHub: [Ayanaanna](https://github.com/Ayanaanna)



⭐ If you find this project interesting, feel free to explore the repository!
