# 🧠 Private RAG Chat

An AI-powered **private knowledge chat** that lets users upload documents (PDFs, Notion exports, etc.) and ask questions securely.  
Built using **LangChain**, **FastAPI**, **PostgreSQL (pgvector)**, and **Next.js** for a modern full-stack experience.

---

## 🚀 Features
- 🗂️ Upload multiple documents (PDF, text, markdown)
- - 🔎 Context-aware Q&A using embeddings (RAG)
  - - 💬 Persistent chat memory per user
    - - 👥 User authentication & roles
      - - 📊 Usage analytics & feedback tracking
        - - 🧩 Observability with OpenTelemetry
         
          - ---

          ## 🏗️ Tech Stack
          - **Frontend:** Next.js 15 + Tailwind + shadcn/ui
          - - **Backend:** FastAPI + LangChain + OpenAI/Gemini
            - - **Database:** PostgreSQL + pgvector
              - - **Deployment:** Vercel (frontend) + Render (API)
               
                - ---

                ## ⚙️ Setup
                ```bash
                git clone https://github.com/ran2207/private-rag-chat
                cd private-rag-chat
                cp .env.example .env
                docker-compose up --build
                ```

                Access the web UI → http://localhost:3000

                ---

                ## 📦 Folder Structure

                ```
                app/         → Next.js frontend
                api/         → FastAPI backend
                rag/         → Embedding, retrieval logic
                db/          → Postgres schemas, migrations
                ops/         → Docker, CI/CD configs
                tests/       → Unit & integration tests
                ```

                ---

                ## 🧠 Roadmap
                - Add multi-user chat history
                - - Add Llama 3 or Gemini support
                  - - Add document summarization
                    - - Add citations viewer
