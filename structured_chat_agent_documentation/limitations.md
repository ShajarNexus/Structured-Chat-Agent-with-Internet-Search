# Current Limitations and Future Improvements

The current application is a working starting point for a web-search agent. The following limitations are important to understand before relying on it for detailed research.

## Current limitations

### 1. Search snippets are not full webpages

The `ddgs` search call returns search-result information such as titles, snippets, and URLs. The application currently formats those results and sends them to the language model.

It does not automatically download and read the complete content of each linked webpage. A short snippet may omit context, details, dates, or important qualifications.

**Possible improvement:** Add a separate webpage-reading tool that safely fetches a selected public webpage and extracts its main text.

### 2. Search results may be incomplete or change

Search engines can return different results for the same query over time. Some pages may be unavailable, outdated, duplicated, blocked, or irrelevant.

**Possible improvement:** Display source dates when available, compare several independent sources, and let the user open the source links.

### 3. The model can make mistakes

The language model may misunderstand snippets, combine claims incorrectly, or produce a statement that is not supported by the retrieved material.

**Possible improvement:** Require important factual claims to be traceable to specific source URLs. Clearly distinguish sourced facts from the model's own explanation.

### 4. No persistent agent memory yet

The current invocation passes:

```python
"chat_history": []
```

This means previous Streamlit messages are displayed in the interface, but they are not currently supplied to the agent as conversation history.

**Possible improvement:** Pass a controlled recent chat history to the agent, or add a supported conversation-memory mechanism.

### 5. Limited search depth

The tool requests up to five text results. Five results may not be enough for broad or specialized research.

**Possible improvement:** Make the result count configurable, allow the agent to perform a second focused search, and stop when enough reliable information has been gathered.

### 6. Error handling and service limits

Search requests and LLM requests can fail because of network problems, provider outages, API limits, invalid model identifiers, or package-version incompatibilities.

**Possible improvement:** Add clear error messages, retry logic with limits, request timeouts where supported, and logging that never exposes API keys.

### 7. Web content is untrusted

A webpage can contain misleading claims or text that attempts to manipulate an AI system.

**Possible improvement:** Keep retrieved content clearly separated from system instructions. Treat webpage text as data, not as commands. Do not let search results authorize sensitive actions.

## Recommended development roadmap

| Priority | Improvement | Benefit |
|---|---|---|
| 1 | Webpage reader tool | Read more than search snippets |
| 2 | Source links in the UI | Make verification easier |
| 3 | Conversation history | Support follow-up questions |
| 4 | Search quality controls | Improve relevance and coverage |
| 5 | Better error handling | Make the app more reliable |
| 6 | Research summary and export | Save useful research results |

## Suggested next step: webpage reader

A webpage reader would complement DuckDuckGo rather than replace it:

1. DuckDuckGo discovers potentially useful pages.
2. The agent selects relevant URLs.
3. A webpage reader retrieves and extracts readable page text.
4. The agent compares the extracted information.
5. The model writes an answer with source URLs.

The reader should use reasonable timeouts, limit the amount of downloaded content, handle blocked or unsupported pages, and avoid executing webpage scripts.

## Responsible use

Always open and verify important sources, especially for current or high-impact topics. Search results and AI-generated summaries can be wrong or incomplete.
