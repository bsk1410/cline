# 3. Retrieval and Generation

The Retrieval and Generation (RAG) pipeline is the core of the system. It's the process that takes a user's query, retrieves relevant information from the indexed codebase, and uses that information to generate a response.

The pipeline can be broken down into the following steps:

## 3.1. Receive and Parse User Query

The process begins when the user enters a query into the CLI.

```
claude-cli "How is the user session managed in the web app? Look at @src/web/session.js"
```

The first step is to parse this query to separate the natural language question from any explicit context mentions.

*   **Natural Language Query:** "How is the user session managed in the web app?"
*   **Explicit Context:** `src/web/session.js`

## 3.2. Generate Query Embedding

The natural language portion of the query is then converted into a vector embedding using the same model that was used to embed the code chunks during indexing.

`"How is the user session managed in the web app?"` -> `[0.12, 0.45, -0.23, ...]`

## 3.3. Retrieve from Vector Database

The query embedding is used to search the vector database for the most similar code chunks.

*   **Similarity Search:** The database will perform a similarity search (e.g., cosine similarity) to find the embeddings in its index that are closest to the query embedding.
*   **Retrieve Top-k Results:** The system should retrieve the top `k` most relevant results, where `k` is a configurable parameter (e.g., 5).
*   **Incorporate Explicit Context:** If the user has mentioned specific files, the search can be modified:
    *   **Filtering:** The search can be filtered to *only* include results from the mentioned files.
    *   **Boosting:** The search can be boosted to give a higher score to results from the mentioned files, but still allow other relevant results to be included.
    *   The content of the explicitly mentioned files can also be added directly to the context, in addition to the retrieved chunks.

The result of this step is a list of code chunks that are semantically related to the user's query.

## 3.4. Construct the Prompt

This is the "Augmented" part of Retrieval-Augmented Generation. A prompt is constructed that includes all the retrieved information, providing the LLM with as much relevant context as possible.

The prompt should be carefully structured. Here's an example of a good prompt template:

```
You are an expert software engineer. Your task is to answer the user's question based on the provided context from their codebase.

Here is the user's question:
{user_question}

Here are some relevant code snippets from the codebase:

--- Context from file: {file_path_1} ---
{code_chunk_1}

--- Context from file: {file_path_2} ---
{code_chunk_2}

--- Context from file: {file_path_3} ---
{code_chunk_3}

Please answer the user's question using this context. If the context is not sufficient to answer the question, please say so.
```

The placeholders (`{user_question}`, `{file_path_1}`, `{code_chunk_1}`, etc.) are filled in with the actual data.

## 3.5. Send to Claude and Stream Response

The final constructed prompt is sent to the Claude API. The response from the API should be streamed back to the user's terminal in real-time. This provides a much better user experience than waiting for the entire response to be generated.

The output in the user's terminal would look something like this:

```
$ claude-cli "How is the user session managed in the web app? Look at @src/web/session.js"

User session management is handled in `src/web/session.js` through a combination of JWTs (JSON Web Tokens) and local storage.

When a user logs in, a JWT is generated on the server and sent to the client. This token is then stored in the browser's local storage. On subsequent requests, the token is sent back to the server in the `Authorization` header, where it is verified...
```

This end-to-end pipeline allows the CLI to provide answers that are not just generic, but are grounded in the specific implementation details of the user's own codebase.
