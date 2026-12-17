# Search Engine LLM (LangChain + Groq + Streamlit)

An interactive **AI Search Agent** powered by **LangChain**, **Groq (`Llama3-8b-8192`)**, and **Streamlit** that combines **DuckDuckGo Web Search**, **Wikipedia**, and **ArXiv Academic Papers** with live streamed ReAct reasoning.

---

## Architecture

```mermaid
flowchart LR
    U[User Query] --> ST[Streamlit Chat UI - app.py]
    ST --> CB[StreamlitCallbackHandler<br/>Live Agent Thoughts & Tool Trace]
    ST --> AG[LangChain Zero-Shot ReAct Agent]
    AG <--> LLM[Groq API - Llama3-8b-8192<br/>streaming=True]
    AG --> T1[DuckDuckGo Web Search]
    AG --> T2[Wikipedia API Wrapper]
    AG --> T3[ArXiv Academic Paper Search]
    AG --> ST
    ST --> U
```

---

## Key Features

- **Multi-Source Tool Routing**: Autonomously selects between **DuckDuckGo** (live web search), **Wikipedia** (encyclopedic knowledge), and **ArXiv** (research papers) based on the user's query.
- **Transparent Streamed Reasoning**: Uses `StreamlitCallbackHandler` so users can inspect every tool call and intermediate reasoning step in real time.
- **Ultra-Fast Inference**: Powered by **Groq** (`ChatGroq` with `streaming=True`) for low-latency chat responses.
- **Session Memory**: Maintains multi-turn conversation history inside `st.session_state`.

---

## Tech Stack

- **Orchestration & Tools:** LangChain (`initialize_agent`, `DuckDuckGoSearchRun`, `WikipediaQueryRun`, `ArxivQueryRun`)
- **LLM Provider:** Groq (`langchain-groq`)
- **Frontend UI:** Streamlit

---

## Project Structure

```text
Search-Engine-LLM/
├── app.py               # Streamlit search agent application
├── requirements.txt     # Python dependencies
├── LICENSE              # Project license
└── README.md
```

---

## Quickstart

```bash
git clone https://github.com/ZiadAdelKhalifa/Search-Engine-LLM.git
cd Search-Engine-LLM
python -m venv .venv
# Windows (PowerShell): .\.venv\Scripts\Activate.ps1
# macOS / Linux:        source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Open `http://localhost:8501`, enter your **Groq API Key** in the sidebar, and ask any live web, factual, or research question.
