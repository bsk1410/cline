# 1. Kilo-Code Architecture

As a fork of `Roo-Code`, the Kilo-Code VS Code extension inherits the same modern, decoupled architecture. It is a TypeScript-based monorepo that uses `pnpm` and `turbo` to manage its packages.

The main components of the architecture are:

1.  **Webview UI:** A React-based single-page application that provides the user interface.
2.  **Extension Host:** The backend of the extension, running in the VS Code extension host process.
3.  **IPC/gRPC Communication:** A communication layer that connects the Webview UI to the Extension Host.

## 1.1. Webview UI

The UI is a React application running in a VS Code webview.

*   **Source Code:** `webview-ui/`
*   **Framework:** React, TypeScript, Vite
*   **Communication:** Communicates with the Extension Host via a custom IPC layer (`@roo-code/ipc`).

## 1.2. Extension Host

The core logic of the extension runs in the VS Code Extension Host.

*   **Source Code:** `src/`
*   **Entry Point:** `src/extension.ts`
*   **Core Logic:** `src/core/`
*   **Services:** `src/services/`

## 1.3. Key Architectural Services

The `src/extension.ts` file reveals the key services that make up the Kilo-Code architecture:

*   **`CloudService`:** Manages authentication and communication with Kilo-Code's cloud services. This is a key feature that differentiates Kilo-Code, as it provides free credits for using proprietary models.
*   **`ContextProxy`:** Manages the context that is provided to the LLM.
*   **`CodeIndexManager`:** Manages the indexing of the codebase for RAG.
*   **`McpServerManager`:** Manages connections to MCP servers.
*   **`GhostProvider`:** A new service in Kilo-Code that provides inline code suggestions. This is a major new feature.
*   **`CommitMessageProvider`:** A service for generating Git commit messages.

This architecture is a solid foundation that has been extended and enhanced by the Kilo-Code project to include new and innovative features. The core patterns of separating the UI from the backend and using a modular, service-based architecture have been maintained.
