# Comparison of Cline, Roo-Code, and Kilo-Code

This document provides a comparison of the three AI coding assistants that have been analyzed: `cline`, `Roo-Code`, and `Kilo-Code`.

## High-Level Summary

*   **`cline`:** The original project, providing a solid foundation for an AI coding assistant with features like tool use, context management, and MCP support. The version analyzed appears to be a standalone application, not a monorepo.
*   **`Roo-Code`:** A fork of `cline` that refactors the project into a `pnpm` monorepo and adds new features like "Custom Modes" and enhanced Gemini tools.
*   **`Kilo-Code`:** A fork of `Roo-Code` that aims to be a "superset" of both projects. It combines the features of its predecessors and adds new capabilities like inline "ghost" suggestions and a cloud service with free credits.

## Feature Comparison

| Feature | `cline` (local version) | `Roo-Code` | `Kilo-Code` |
| --- | --- | --- | --- |
| **Core Architecture** | VS Code Ext, TypeScript | Monorepo (pnpm, turbo) | Monorepo (pnpm, turbo) |
| **UI** | Webview (React) | Webview (React) | Webview (React) |
| **Communication** | gRPC | Custom IPC (gRPC-based) | Custom IPC (gRPC-based) |
| **Context Management** | AST-based (`tree-sitter`) | AST-based (`tree-sitter`) | AST-based (`tree-sitter`) |
| **Code Indexing / RAG** | Yes (inferred) | Yes (`qdrant`) | Yes (`qdrant`) |
| **Tool Use** | Yes | Yes | Yes |
| **MCP Support** | Yes | Yes | Yes |
| **Custom Modes** | No | Yes | Yes |
| **Inline Suggestions** | No | No | Yes ("ghost" provider) |
| **Cloud Service** | No | No | Yes (with free credits) |
| **Commit Message Generation** | Yes (basic) | Yes (basic) | Yes (enhanced) |
| **Open Source** | Yes | Yes | Yes |

## Detailed Comparison

### Architecture

All three projects share a similar high-level architecture: a VS Code extension with a React-based webview UI and a backend that runs in the extension host. The main architectural difference is that `Roo-Code` and `Kilo-Code` are structured as monorepos, which makes it easier to manage the different parts of the application (e.g., the extension, the webview, and shared packages).

### Context and Indexing

All three projects use `tree-sitter` for code analysis, which is a powerful way to build context for the LLM. `Roo-Code` and `Kilo-Code` use the `qdrant` vector database for their RAG implementation, which suggests a sophisticated and scalable approach to codebase indexing.

### Features

*   **`cline`** provides the core feature set that the other two projects are built on: tool use, context management, and MCP support.
*   **`Roo-Code`** builds on this foundation by adding "Custom Modes" and enhancing the support for Gemini models.
*   **`Kilo-Code`** takes this a step further by adding the "ghost" provider for inline suggestions, which is a major new feature that significantly improves the user experience. It also adds a cloud service with free credits, which lowers the barrier to entry for new users.

## Conclusion

The evolution from `cline` to `Roo-Code` to `Kilo-Code` is a great example of how open-source projects can be forked and extended to create new and innovative products.

*   **`cline`** is the original innovator, providing the core ideas and architecture.
*   **`Roo-Code`** refactors and improves upon the original, adding new features and a more modern project structure.
*   **`Kilo-Code`** is the most feature-rich of the three, combining the best of its predecessors and adding its own unique and powerful capabilities.

For a developer looking to learn how to build an AI coding assistant, all three projects are valuable resources. `cline` provides a good starting point, `Roo-Code` shows how to structure a more complex application, and `Kilo-Code` demonstrates how to add advanced features like inline suggestions and cloud services.
