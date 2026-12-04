# Agent Workflow

This document explains what happens after a user asks the Structured Chat Agent a question.

## Example question

> What are important developments in Agentic AI in 2026?

## Step-by-step execution

### Step 1: Receive the question

The user enters a question in the Streamlit chat box. The application displays the user's message and sends it to the LangChain executor:

```python
response = agent_executor.invoke({
    "input": question,
    "chat_history": []
})
```

In the current version, `chat_history` is passed as an empty list. The Streamlit interface displays earlier messages, but the agent is not yet given those messages as conversational memory.

### Step 2: Interpret the question

The Groq language model receives the system instructions and user question. It decides whether the answer requires current or external information.

For a question about recent developments, the instructions tell the agent to use web search.

### Step 3: Select the search tool

If search is needed, the model returns a structured action identifying `web_search` and providing a search query.

Conceptually, the action looks like this:

```json
{
  "action": "web_search",
  "action_input": "important Agentic AI developments in 2026"
}
```

The exact accepted shape is determined by the installed LangChain structured-chat parser and the prompt used by the application.

### Step 4: Execute DuckDuckGo search

The executor calls the Python tool:

```python
results = DDGS().text(query, max_results=5)
```

The search tool attempts to retrieve up to five text results for the query.

### Step 5: Format the results

For each result, the function extracts fields such as:

- `title`: the result's title.
- `body`: a short description or snippet.
- `href`: the result URL.

The function combines these fields into text and returns that text to the agent.

### Step 6: Read the observations

The agent receives the tool output. The language model can use the returned snippets and URLs to identify relevant points and combine information from the results.

The current tool does not automatically open every result URL or read the complete webpage.

### Step 7: Generate the final answer

After reviewing the available search results, the model returns a final answer. The prompt asks it to avoid inventing facts, explain when results are insufficient, and include source URLs.

### Step 8: Display the answer and search activity

Streamlit displays the final response. The **View Agent Search Activity** expander shows the intermediate steps, including the tool name, tool input, and returned search results.

## Simplified workflow

```text
User asks a question
        |
        v
Streamlit receives it
        |
        v
LangChain AgentExecutor
        |
        v
Groq model decides what to do
        |
        +---- Search not needed ----> Final answer
        |
        v
Structured action: web_search
        |
        v
Python web_search function
        |
        v
DuckDuckGo returns search results
        |
        v
Results are sent back to the agent
        |
        v
Groq writes the final answer
        |
        v
Streamlit displays answer and search activity
```

## Important distinction

DuckDuckGo is the search provider; it does not write the final answer. Groq provides the language model; it does not independently guarantee that its answer is correct. LangChain coordinates the model and the Python search tool.
