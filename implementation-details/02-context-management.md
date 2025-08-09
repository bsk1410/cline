# 2. Context Management

Context is the information that the Claude Code CLI provides to the LLM to help it understand the user's request. Effective context management is key to getting relevant and accurate responses. The proposed system uses a combination of implicit and explicit context.

## 2.1. Implicit Context (Retrieval-Augmented Generation)

Implicit context is the information that is automatically retrieved from the indexed codebase. This is the "magic" of the Retrieval-Augmented Generation (RAG) system. When the user asks a question, the system doesn't just send the question to Claude; it first searches the indexed codebase for relevant code snippets and includes them in the prompt.

*   **How it works:**
    1.  The user's query is converted into an embedding.
    2.  This query embedding is used to search the vector database for the most similar code chunk embeddings.
    3.  The top N most similar code chunks are retrieved.
    4.  The content of these chunks is formatted and added to the prompt that is sent to Claude.

*   **Benefits:**
    *   **Automatic:** The user doesn't have to manually find and provide the relevant code.
    *   **Comprehensive:** The system can find relevant code from anywhere in the codebase, even in files the user might not have thought to look at.
    *   **Efficient:** The system only retrieves the most relevant snippets, which helps to keep the prompt within the LLM's context window.

## 2.2. Explicit Context (User-Defined)

Explicit context is information that the user intentionally adds to the conversation. This is useful when the user knows that a specific file or directory is relevant to their task, or when the implicit context retrieval is not sufficient.

The CLI should allow users to "mention" files or directories to add them to the current context. For example:

```
claude-cli "How do I use the `process_data` function? I'm working in @src/data/utils.py"
```

*   **How it works:**
    1.  The CLI parses the user's input to identify any mentioned files or directories (e.g., anything starting with `@`).
    2.  The content of these files is read and added to a separate "explicit context" buffer.
    3.  When the RAG system retrieves information, it should prioritize the explicit context. This can be done in a few ways:
        *   **Boosted Search:** The search can be biased to favor results from the explicitly mentioned files.
        *   **Direct Injection:** The content of the mentioned files can be directly injected into the prompt, alongside the implicitly retrieved context. Care must be taken not to exceed the context window size.

*   **Context Lifetime:** The explicit context should persist for the duration of the current "task" or "session." The user should also be able to clear the explicit context or view the current context.

## 2.3. Combining Implicit and Explicit Context

The final prompt sent to Claude will be a combination of the user's query, the implicitly retrieved code snippets, and the explicitly provided context.

A sample prompt might look like this:

```
You are a helpful coding assistant. Here is some context from the user's codebase.

**From your automatic search:**

File: `src/processing/main.py`
```python
def process_data(data):
    # ... implementation ...
```

**User-added files:**

File: `src/data/utils.py`
```python
# ... content of utils.py ...
```

**User's Question:** How do I use the `process_data` function? I'm working in @src/data/utils.py
```

This combination of automatically retrieved and user-specified context provides a powerful way to give the LLM the information it needs to be a truly helpful coding assistant.
