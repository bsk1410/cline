# 5. Model Context Protocol (MCP) in Roo-Code

The Model Context Protocol (MCP) is a key feature of Roo-Code that allows for the extension of its capabilities through custom tools. As a fork of `cline`, Roo-Code inherits its support for MCP and builds upon it.

## 5.1. What is MCP?

MCP is a standardized protocol that enables an AI assistant to discover and use tools hosted on an external server. This allows developers to create and share new tools for the AI without modifying the core application.

The protocol specifies how the assistant can:

*   Discover the tools available on an MCP server.
*   Get the schema for each tool (name, description, arguments, etc.).
*   Execute a tool with a given set of arguments.

## 5.2. How Roo-Code Uses MCP

Roo-Code's implementation of MCP is managed by the `McpServerManager` class, which can be found in `src/services/mcp/McpServerManager.ts`.

*   **`McpServerManager`:** This class is responsible for:
    *   Managing the list of connected MCP servers.
    *   Connecting to the servers and discovering the available tools.
    *   Providing the tool schemas to the `ContextProxy`, so that they can be included in the system prompt.
*   **`useMcpTool`:** Roo-Code likely has a generic tool (similar to `cline`'s `useMcpTool`) that is used to execute tools on a connected MCP server. When the LLM wants to use an MCP tool, it calls this generic tool with the name of the server and the name of the tool to execute.

## 5.3. Marketplace and Custom Tools

The Roo-Code `README.md` mentions a "Marketplace" and the ability to create custom tools. This suggests that Roo-Code is building an ecosystem around MCP.

*   **Marketplace:** The marketplace is likely a curated list of community-contributed MCP servers that users can easily add to their Roo-Code instance.
*   **Custom Tools:** The ability to create custom tools means that users can write their own MCP servers to integrate Roo-Code with their own internal systems and APIs.

The support for MCP makes Roo-Code a highly extensible and customizable platform. By leveraging the power of community-contributed and custom-built tools, users can adapt Roo-Code to their specific needs and workflows. This is a powerful feature that sets it apart from many other AI coding assistants.
