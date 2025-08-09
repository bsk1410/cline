# 2. Roo-Code Context and Indexing

Roo-Code has a sophisticated system for understanding the user's codebase, which is a key part of its ability to provide accurate and relevant assistance. This system is built on two main pillars: codebase indexing for retrieval-augmented generation (RAG), and flexible context management.

## 2.1. Codebase Indexing

Roo-Code uses a codebase indexing system to create a searchable knowledge base of the user's code. This allows it to quickly find relevant code snippets to provide as context to the LLM.

*   **`CodeIndexManager`:** The core of the indexing system is the `CodeIndexManager`, which is located in `src/services/code-index/manager.ts`. This class is responsible for:
    *   Discovering the files in the workspace.
    *   Parsing the files using `tree-sitter`.
    *   Splitting the code into semantic chunks.
    *   Generating embeddings for each chunk.
    *   Storing the embeddings in a vector database.
*   **Vector Database (`qdrant`):** The `package.json` for the `src` package includes the `@qdrant/js-client-rest` dependency. This indicates that Roo-Code uses [Qdrant](https://qdrant.tech/) as its vector database. Qdrant is a powerful, open-source vector database that is well-suited for this type of application. It allows for efficient storage and retrieval of vector embeddings.
*   **Incremental Indexing:** The `CodeIndexManager` likely implements a strategy for incremental indexing, so that it only needs to re-index the files that have changed, rather than the entire codebase.

## 2.2. Context Management

The context that is provided to the LLM is managed by the `ContextProxy` class, which is located in `src/core/config/ContextProxy.ts`. This class is responsible for combining the various sources of context into a single prompt.

The sources of context include:

*   **Implicit Context (RAG):** When the user asks a question, the `ContextProxy` uses the `CodeIndexManager` to retrieve the most relevant code snippets from the indexed codebase.
*   **Explicit Context (`@` Mentions):** The user can explicitly add files and directories to the context using `@` mentions. The `ContextProxy` is responsible for reading the content of these files and including them in the prompt.
*   **Conversation History:** The history of the conversation is also included in the context.
*   **Custom Modes:** Roo-Code has a feature called "Custom Modes," which are essentially different personas or system prompts for the AI. The `ContextProxy` is responsible for including the appropriate system prompt based on the selected mode.

By combining these different sources of context, the `ContextProxy` is able to create a rich and detailed prompt that gives the LLM all the information it needs to answer the user's question accurately. The separation of the `CodeIndexManager` and the `ContextProxy` is a good architectural pattern, as it decouples the indexing process from the context management logic.
