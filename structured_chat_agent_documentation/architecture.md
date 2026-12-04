# System Architecture

## Overview

The application follows a tool-using agent architecture. Streamlit receives the user's message, LangChain runs the structured-chat agent, Groq supplies the language model, and DuckDuckGo provides web search results when the agent calls the search tool.

## Architecture diagram

```mermaid
flowchart TD
    U[User] --> UI[Streamlit chat interface]
    UI --> AE[LangChain AgentExecutor]
    AE --> LLM[Groq language model]
    LLM -->|Structured JSON action| AE
    AE -->|Calls web_search| TOOL[Python web_search tool]
    TOOL --> DDG[DuckDuckGo via ddgs]
    DDG -->|Titles, snippets, URLs| TOOL
    TOOL -->|Search observations| AE
    AE --> LLM
    LLM -->|Final answer| UI
    UI --> U
```

## Components

### 1. Streamlit interface

Streamlit displays the conversation and accepts new questions through `st.chat_input`. It also displays the final answer and provides an expandable area for inspecting intermediate agent steps.

### 2. LangChain agent and executor

The project uses:

- `create_structured_chat_agent` to build an agent that follows a structured JSON action format.
- `AgentExecutor` to run the agent, execute requested tools, return observations to the agent, and stop when a final answer is produced or an execution limit is reached.

The prompt includes the available tool descriptions and names, the user's input, and the agent scratchpad. In this structured-chat setup, the scratchpad is inserted into the human-message template as text:

```python
("human", "{input}\n\n{agent_scratchpad}")
```

Do not replace this with a `MessagesPlaceholder` for `agent_scratchpad` in this implementation: the structured-chat agent formats its scratchpad as a string.

### 3. Groq language model

`ChatGroq` sends prompts to a model hosted by Groq. The model interprets the question, decides whether a tool is needed, reads the search observation, and writes the final response.

The model identifier is configured in `app.py`. It must match a model currently available to the account and supported by the installed Groq/LangChain integration.

### 4. DuckDuckGo search tool

The Python function decorated with `@tool` exposes `web_search(query: str)` to the agent.

Its core operation is:

```python
results = DDGS().text(query, max_results=5)
```

The function formats each result using its title, body/description, and `href` URL, then returns the formatted text to the agent.

### 5. Environment configuration

`python-dotenv` loads `GROQ_API_KEY` from `.env`. The application stops with an error if the key is missing.

## Request and response flow

1. A user submits a question in Streamlit.
2. Streamlit passes the question to `agent_executor.invoke`.
3. The agent prompt tells the model which tools are available and the required action format.
4. The model either produces a final answer or requests `web_search`.
5. `AgentExecutor` runs the Python search function.
6. DuckDuckGo returns a list of search results.
7. The tool returns formatted result text to the agent.
8. The model uses the observations to compose its final answer.
9. Streamlit displays the answer and makes intermediate steps available for inspection.

## What “structured” means here

The agent is instructed to express its next action in a JSON-like structure with an action name and action input. The LangChain structured-chat parser interprets that output and the executor runs the corresponding tool.

This is a prompt-driven structured-chat agent. It should not be described as native function/tool calling unless the implementation is deliberately changed to use the model provider's native tool-calling interface.
