# 1. Roo-Code Architecture

The Roo-Code VS Code extension is built on a modern, decoupled architecture that separates the user interface from the core application logic. As a fork of `cline`, it shares a very similar architectural pattern. The project is structured as a monorepo using `pnpm` and `turbo`.

The main components of the architecture are:

1.  **Webview UI:** A React-based single-page application that provides the user interface.
2.  **Extension Host:** The backend of the extension, running in the VS Code extension host process.
3.  **IPC/gRPC Communication:** A communication layer that connects the Webview UI to the Extension Host.

Here is a high-level diagram of the architecture:

```
+--------------------------------+
|         VS Code Window         |
|                                |
|  +--------------------------+  |
|  |       Webview UI         |  |
|  | (React, in webview-ui/)  |  |
|  +--------------------------+  |
|              ^               |
|              | IPC / gRPC    |
|              v               |
|  +--------------------------+  |
|  |     Extension Host       |  |
|  | (TypeScript, in src/)    |  |
|  +--------------------------+  |
|                                |
+--------------------------------+
```

## 1.1. Webview UI

The user interface of Roo-Code is a React application that runs inside a VS Code [webview](https://code.visualstudio.com/api/extension-guides/webview).

*   **Source Code:** The source code for the UI is located in the `webview-ui/` package within the monorepo.
*   **Framework:** It uses React with TypeScript and Vite for development and bundling.
*   **Communication:** The UI communicates with the Extension Host using a custom IPC (Inter-Process Communication) layer, which is likely built on top of gRPC-web, given the similarities to `cline`. The `@roo-code/ipc` workspace package likely contains the generated client code for this communication.

## 1.2. Extension Host

The core logic of the extension runs in the VS Code Extension Host, which is a Node.js environment.

*   **Source Code:** The source code for the Extension Host is located in the `src/` package at the root of the monorepo.
*   **Entry Point:** The main entry point is `src/extension.ts`. This file is responsible for initializing the extension, registering commands, and creating the webview providers.
*   **Core Logic:** The `src/core/` directory contains the main business logic of the application. The structure is very similar to `cline`, with directories for controllers, tasks, and tools.
*   **Services:** The `src/services/` directory contains various services, such as `CodeIndexManager` for handling RAG, and `McpServerManager` for MCP.

## 1.3. IPC/gRPC Communication

The Webview UI and the Extension Host communicate with each other using a custom IPC layer.

*   **Protocol Definitions:** While the `proto` directory is not at the root level like in the local `cline` repository, the use of gRPC is implied by the dependencies and the overall architecture. The protocol definitions are likely located within one of the `packages/`.
*   **Code Generation:** The monorepo is set up to generate the necessary client and server code from the protocol definitions, ensuring type-safe communication between the UI and the backend.
*   **Server:** An IPC or gRPC server is started in the Extension Host to handle requests from the UI.
*   **Client:** A corresponding client is used in the Webview UI to make requests to the server.

This architecture is robust and scalable, allowing for the independent development of the UI and the backend, while maintaining a strongly-typed communication channel between them. The use of a monorepo with `pnpm` and `turbo` helps to manage the dependencies and build process for the different parts of the application.
