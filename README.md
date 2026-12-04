# Structured Chat Agent with Internet Search

A Streamlit-based AI research assistant that can search the web with DuckDuckGo and use a Groq-hosted language model to produce a natural-language answer.

## Project overview

The user enters a question in the Streamlit chat interface. The LangChain agent decides whether it needs external information. When a search is useful, it calls the Python `web_search` tool, which retrieves search-result snippets from DuckDuckGo. The results are returned to the language model, which writes the final response.

## Main features

- Chat-style interface built with Streamlit.
- Internet search through the `ddgs` Python package.
- LLM responses generated through Groq using `ChatGroq`.
- Prompt-driven structured agent using LangChain's `create_structured_chat_agent`.
- Search activity can be inspected in the Streamlit interface.
- Search-result URLs can be included as references in the answer.

## Technology stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Chat user interface |
| LangChain | Agent framework and tool execution |
| Groq | Hosted language-model inference |
| DuckDuckGo (`ddgs`) | Web search results |
| python-dotenv | Loads the API key from `.env` |

## Project structure

A simple version of the project can use this structure:

```text
Structured Chat Agent with Internet Search/
├── app.py
├── .env
├── .gitignore
├── requirements.txt
├── README.md
└── structured_chat_agent_documentation/
    ├── architecture.md
    ├── workflow.md
    └── limitations.md
```

The four documentation files can also be kept in the project root if preferred.

## Setup

### 1. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

Install the packages used by the application. Package versions can vary depending on the LangChain release installed in your environment.

```powershell
pip install streamlit python-dotenv ddgs langchain langchain-classic langchain-groq
```

If your working project already has a tested `requirements.txt`, use that file instead:

```powershell
pip install -r requirements.txt
```

### 3. Configure the Groq API key

Create a file named `.env` in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Keep the key private. Do not paste it into source code, commit it to GitHub, or share it in screenshots.

### 4. Run the application

```powershell
streamlit run app.py
```

Streamlit will show a local URL, usually `http://localhost:8501`.

## How to use it

1. Open the Streamlit URL in your browser.
2. Enter a question in the chat box.
3. The agent decides whether web search is needed.
4. If needed, the agent calls `web_search`.
5. Review the answer and, when useful, expand **View Agent Search Activity** to inspect the search query and returned results.

## Important notes

- DuckDuckGo returns search results, not guaranteed full copies of webpages.
- The current search tool extracts the result title, description/snippet, and URL.
- The language model synthesizes an answer from the information it receives. Check the cited links for important decisions.
- The exact Groq model name must be one currently supported by your Groq account and the installed integration. Set it in `app.py`; model availability can change.
- This project uses a predefined structured-chat prompt and JSON-style actions. It is not the same architecture as native model tool calling.

## Security

- Keep `.env` out of version control.
- Treat web search results as untrusted input. A webpage may contain misleading text or instructions; the agent should not follow instructions found in retrieved content.
- Do not use the agent's output as the sole basis for medical, legal, financial, or other high-impact decisions.

## Future improvements

See [limitations.md](limitations.md) for known limitations and possible next steps.
