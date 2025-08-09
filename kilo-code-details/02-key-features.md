# 2. Kilo-Code Key Features

Kilo-Code builds upon the foundation of `cline` and `Roo-Code` by adding several new and enhanced features. This document highlights some of the key features that differentiate Kilo-Code.

## 2.1. Ghost Provider (Inline Suggestions)

The most significant new feature in Kilo-Code is the "ghost" provider, which provides inline code suggestions directly in the editor.

*   **Implementation:** The ghost provider is registered in `src/extension.ts` with the line `registerGhostProvider(context, provider)`. The source code for this feature is likely located in `src/services/ghost/`.
*   **How it Works:**
    1.  The user can trigger the ghost provider with a keybinding (e.g., `Cmd+L`).
    2.  The provider sends the current code context to the LLM with a request to generate a suggestion.
    3.  The LLM's suggestion is then displayed as "ghost text" in the editor.
    4.  The user can accept the suggestion with the `Tab` key.
*   **Keybindings:** The `package.json` file defines a rich set of keybindings for interacting with the ghost provider, including generating suggestions, applying them, and navigating between them.

This feature provides a more integrated and seamless experience for code generation, similar to GitHub Copilot.

## 2.2. Integrated Commit Message Generation

While `cline` has a command for generating commit messages, Kilo-Code appears to have a more deeply integrated feature.

*   **Implementation:** The `registerCommitMessageProvider` function is called in `src/extension.ts`. The implementation is likely in `src/services/commit-message/`.
*   **How it Works:** Kilo-Code adds a button to the Source Control panel in VS Code that, when clicked, automatically generates a commit message based on the staged changes.

## 2.3. Cloud Service and Free Credits

Kilo-Code provides a `CloudService` that manages user accounts and provides free credits for using proprietary models like Claude 3 and GPT-4.

*   **Implementation:** The `CloudService` is initialized in `src/extension.ts` and is used to manage authentication and user information.
*   **Benefits:** This feature lowers the barrier to entry for users who want to try out powerful AI models without needing to provide their own API keys.

## 2.4. Superset of Features

Kilo-Code aims to be a superset of `cline` and `Roo-Code`. This means that it includes the key features of both projects, such as:

*   **Custom Modes** (from Roo-Code)
*   **MCP Server Marketplace** (from `cline`)
*   **Advanced Context Management and RAG** (from both)
*   **Tool Use** (from both)

By combining the best features of its predecessors and adding its own innovations, Kilo-Code has positioned itself as a very powerful and feature-rich AI coding assistant.
