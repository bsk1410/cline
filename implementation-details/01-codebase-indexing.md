# 1. Codebase Indexing

Codebase indexing is the process of converting a project's source code into a searchable format that a Large Language Model (LLM) can use. The goal is to create a retrievable knowledge base that represents the semantics of the code. This is achieved by generating vector embeddings for code chunks and storing them in a vector database.

The indexing process can be broken down into the following steps:

1.  **File Discovery:** Identify all relevant source code files in the repository.
2.  **Code Parsing and Chunking:** Split the code into small, semantically meaningful chunks.
3.  **Embedding Generation:** Convert each code chunk into a numerical vector (an embedding).
4.  **Vector Storage:** Store the embeddings in a vector database for efficient retrieval.

This process typically runs in the background and should be triggered whenever the codebase changes.

## 1.1. File Discovery

The first step is to gather a list of all files to be indexed. It's important to exclude files that are not relevant to the codebase's logic, such as build artifacts, dependencies, and documentation.

*   **Respect `.gitignore`:** The file discovery process should automatically parse the repository's `.gitignore` file and exclude any files or directories that match its patterns.
*   **Custom Ignore Files:** It's also a good practice to support a custom ignore file, such as `.claudeignore` or `.codecontextignore`. This allows users to explicitly exclude files from the index that might not be in `.gitignore`, such as large data files or generated code that they don't want the AI to focus on.
*   **File Types:** By default, the indexer should focus on text-based source code files and ignore binary files. This can be done by checking file extensions or using a library to detect file types.

## 1.2. Code Parsing and Chunking

Once the files have been identified, their content needs to be split into smaller chunks. Simply splitting the code by a fixed number of lines or characters is not ideal, as it can break up related code blocks. A more sophisticated approach is to use a code parser to create an Abstract Syntax Tree (AST) and then chunk the code based on its structure.

*   **Use a Parser like `tree-sitter`:** `tree-sitter` is an excellent choice for this task. It's a fast, incremental parser that supports a wide variety of programming languages. It can parse the source code into an AST, which represents the code's structure.
*   **Chunk by Semantic Units:** Using the AST, the code can be split into semantic units like functions, classes, methods, or even smaller blocks like loops and conditional statements. Each chunk should be a self-contained unit of logic.
*   **Include Metadata:** Each chunk should be stored with metadata that includes the file path, the start and end line numbers, and the name of the function or class it belongs to. This is crucial for retrieving the context and presenting it to the user.

For example, a Python function would be extracted as a single chunk:

```python
def my_function(arg1, arg2):
    """This is a docstring."""
    result = arg1 + arg2
    return result
```

This chunk would be stored with metadata like: `{ "file": "my_module/main.py", "start_line": 10, "end_line": 14, "name": "my_function" }`.

## 1.3. Embedding Generation

After the code is chunked, each chunk needs to be converted into a vector embedding. An embedding is a numerical representation of the semantic meaning of the text.

*   **Choose an Embedding Model:** It's important to use an embedding model that is trained or fine-tuned on code. General-purpose text embedding models may not capture the nuances of programming languages. Models like `sentence-transformers/all-MiniLM-L6-v2` are a good starting point, but specialized models for code are becoming more common.
*   **Generate Embeddings:** For each code chunk, the text is passed to the embedding model, which outputs a high-dimensional vector. This vector represents the chunk's meaning in a way that can be compared with other vectors.

## 1.4. Vector Storage

The generated embeddings need to be stored in a way that allows for fast and efficient similarity searches. This is where a vector database comes in.

*   **Choose a Vector Database:** For a local CLI tool, an in-memory or file-based vector database is a good choice.
    *   **FAISS (Facebook AI Similarity Search):** A library for efficient similarity search and clustering of dense vectors. It's very fast and can be run locally.
    *   **ChromaDB:** An open-source embedding database that is designed to be easy to use and can be run in-process with a Python application. It also offers a client-server mode if needed.
*   **Store Embeddings and Metadata:** The vector database will store the embedding for each code chunk, along with the metadata (file path, line numbers, etc.). The database should be indexed in a way that allows for quick retrieval of the most similar vectors to a given query vector.

## 1.5. Incremental Indexing

Re-indexing the entire codebase every time a file changes is inefficient. The system should support incremental indexing.

*   **File Hashing:** When a file is indexed, the system should store a hash of its content (e.g., a SHA-256 hash).
*   **Detecting Changes:** Before indexing, the system can quickly scan the codebase and compare the current hash of each file with the stored hash.
    *   If a file is new, it should be indexed.
    *   If a file has been modified (the hash has changed), the old embeddings for that file should be removed from the vector database, and the file should be re-indexed.
    *   If a file has been deleted, all of its associated embeddings should be removed from the database.
*   **Background Process:** The indexing process should run as a background task that watches the file system for changes, so it doesn't block the user from using the CLI.
