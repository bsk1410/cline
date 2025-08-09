# 4. CLI Commands

The user will interact with the system through a set of commands in the `claude-cli` tool. The commands should be designed to be intuitive and provide control over the indexing and context management features.

The main entry point for asking a question will be the default command. Other features will be organized under sub-commands like `index` and `context`.

## 4.1. Main Query Command

This is the primary command that users will use to ask questions and get help with their code.

### `claude-cli "<query>"`

*   **Description:** Asks a question to Claude, using the indexed codebase for context.
*   **Arguments:**
    *   `<query>`: The user's question in natural language. The query can include `@` mentions to add files or directories to the context for this specific query.
*   **Example:**
    ```bash
    claude-cli "Refactor the `calculate_totals` function in @src/billing.py to be more efficient."
    ```

## 4.2. Index Management Commands

These commands are used to control the codebase indexing process.

### `claude-cli index build`

*   **Description:** Builds or rebuilds the codebase index. This command will scan the repository, chunk the files, generate embeddings, and store them in the local vector database.
*   **Options:**
    *   `--force`: Forces a full rebuild of the index, even if an up-to-date index already exists.
*   **Example:**
    ```bash
    claude-cli index build
    ```

### `claude-cli index status`

*   **Description:** Shows the current status of the index.
*   **Output:** This command should display information like:
    *   The location of the index.
    *   The number of files indexed.
    *   The total number of code chunks.
    *   The last time the index was updated.
*   **Example:**
    ```bash
    claude-cli index status
    ```

### `claude-cli index clean`

*   **Description:** Deletes the existing codebase index. This is useful if the index becomes corrupted or if the user wants to start fresh.
*   **Example:**
    ```bash
    claude-cli index clean
    ```

## 4.3. Context Management Commands

These commands are used to manage the explicit context for a session. This provides a way to "pin" files or directories to the context for a series of related questions.

### `claude-cli context add <path>`

*   **Description:** Adds a file or directory to the current session's context. The content of this file will be prioritized when answering subsequent questions.
*   **Arguments:**
    *   `<path>`: The path to the file or directory to add.
*   **Example:**
    ```bash
    claude-cli context add src/api/
    ```

### `claude-cli context list`

*   **Description:** Shows the files and directories that are currently in the session's context.
*   **Example:**
    ```bash
    claude-cli context list
    ```

### `claude-cli context clear`

*   **Description:** Clears the current session's context, removing all explicitly added files and directories.
*   **Example:**
    ```bash
    claude-cli context clear
    ```
