# football-performance-GenAI-RAG-Agent

A RAG (Retrieval-Augmented Generation) AI agent that answers natural 
language questions about Premier league player performance using real 
match-by-match data from the 2025/26 season.

## What it does
Ask questions like "Who has been the most consistent performer?" or 
"Which players underperform in away games?" and get grounded, 
data-backed answers — not hallucinated guesses.

## Architecture
- **Data**: Match-level player performance stats (goals, assists, 
  ratings, shots, etc.)
- **Embeddings**: HuggingFace `bge-small-en-v1.5` (runs locally)
- **Vector Store**: ChromaDB (local vector database)
- **LLM**: Google Gemini 2.0 Flash 
- **Framework**: LlamaIndex

## How it works
1. Each match record is converted into a natural language document
2. Documents are embedded and stored in a vector database
3. User questions retrieve the most relevant records
4. Gemini generates an answer grounded in retrieved data

## Why I built this
As a Product Manager, I proposed a similar RAG-based AI assistant 
architecture for a production SaaS platform at my workplace. I built 
this project to validate the architecture hands-on — understanding 
chunking strategy, retrieval quality, and where RAG succeeds or fails 
on real structured data — before recommending it for production.

## Run it yourself
Open `arsenal_rag.ipynb` in Google Colab, add your free Gemini API 
key (get one at aistudio.google.com), and run all cells.

## Sample queries
- "Who has been Arsenal's most consistent performer this season?"
- "Compare Saka and Odegaard's recent form"
- "Which players underperform in away games?"
