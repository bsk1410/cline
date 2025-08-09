# Kilo-Code: Implementation Details

This document provides a detailed breakdown of the "Kilo-Code" VS Code extension, based on an analysis of its source code on GitHub. Kilo-Code is a fork of `Roo-Code`, which is itself a fork of `cline`. As such, it inherits the core architecture and features of its predecessors, while also adding its own unique capabilities.

## Relationship to Cline and Roo-Code

Kilo-Code aims to be a "superset" of `cline` and `Roo-Code`, combining the best features of both projects and adding new ones. This analysis will highlight the key implementation details of Kilo-Code, with a focus on what makes it different from its parent projects.

## Architecture Overview

Kilo-Code follows the same modern, decoupled architecture as `cline` and `Roo-Code`. It's a VS Code extension written in TypeScript, with a React-based webview UI and a backend that runs in the extension host.

## Document Structure

The following documents provide a more detailed look at the different components of the system:

*   **[01-architecture.md](./01-architecture.md):** A detailed look at the overall architecture.
*   **[02-key-features.md](./02-key-features.md):** An explanation of Kilo-Code's key features, including the new "ghost" provider for inline suggestions.
*   **[03-comparison.md](./03-comparison.md):** A comparison of `cline`, `Roo-Code`, and `Kilo-Code`.
