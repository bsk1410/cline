# 1. Cline Architecture

The Cline VS Code extension is built on a modern, decoupled architecture that separates the user interface from the core application logic. This allows for a flexible and maintainable codebase.

The main components of the architecture are:

1.  **Webview UI:** A React-based single-page application that provides the user interface.
2.  **Extension Host:** The backend of the extension, running in the VS Code extension host process.
3.  **gRPC Communication:** A communication layer that connects the Webview UI to the Extension Host.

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
|              | gRPC-web      |
|              v               |
|  +--------------------------+  |
|  |     Extension Host       |  |
|  | (TypeScript, in src/)    |  |
|  +--------------------------+  |
|                                |
+--------------------------------+
```

## 1.1. Webview UI

The user interface of Cline is a React application that runs inside a VS Code [webview](https://code.visualstudio.com/api/extension-guides/webview). This approach allows for a rich, interactive UI to be built using standard web technologies.

*   **Source Code:** The source code for the UI is located in the `webview-ui/` directory.
*   **Framework:** It uses React with TypeScript and Vite for development and bundling.
*   **Communication:** The UI communicates with the Extension Host using gRPC-web. The gRPC client is generated from the `.proto` files and provides a strongly-typed way to call the backend services.

## 1.2. Extension Host

The core logic of the extension runs in the VS Code Extension Host, which is a Node.js environment. This is where the main application state is managed and where the extension interacts with the VS Code API.

*   **Source Code:** The source code for the Extension Host is located in the `src/` directory.
*   **Entry Point:** The main entry point is `src/extension.ts`. This file is responsible for initializing the extension, registering commands, and creating the webview providers.
*   **Core Logic:** The `src/core/` directory contains the main business logic of the application, including:
    *   `src/core/controller/`: Handles the gRPC requests from the UI.
    *   `src/core/task/`: Manages the state of a task.
    *   `src/core/tools/`: Implements the tools that the AI can use.
*   **Services:** The `src/services/` directory contains various services that are used by the core logic, such as services for interacting with Git, the file system, and the LLM APIs.

## 1.3. gRPC Communication

The Webview UI and the Extension Host communicate with each other using gRPC. This provides a robust and efficient way to send data between the two processes.

*   **Protocol Definitions:** The gRPC services and messages are defined in `.proto` files in the `proto/` directory.
*   **Code Generation:** The `package.json` includes scripts for generating the TypeScript client and server code from the `.proto` files. This ensures that the communication between the UI and the backend is always in sync.
*   **Server:** A gRPC server is started in the Extension Host to handle requests from the UI. The implementation of the gRPC services can be found in `src/core/controller/`.
*   **Client:** A gRPC-web client is used in the Webview UI to make requests to the server. The client code is generated and provides a simple, asynchronous API for interacting with the backend.

This architecture provides a clear separation of concerns and allows the UI and the backend to be developed and tested independently. The use of gRPC ensures that the communication between them is efficient and type-safe.
