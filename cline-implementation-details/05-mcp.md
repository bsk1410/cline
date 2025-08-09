# 5. Model Context Protocol (MCP)

The Model Context Protocol (MCP) is a powerful feature that allows Cline to extend its capabilities with custom tools. MCP is a standardized protocol that allows an AI assistant to discover and use tools that are hosted on a separate server.

## 5.1. What is MCP?

MCP is a specification for how an AI assistant can communicate with a "tool server." The protocol defines how the assistant can:

*   **Discover available tools:** The assistant can ask the server for a list of the tools it provides.
*   **Get tool schemas:** For each tool, the assistant can get a schema that describes what the tool does, what arguments it takes, and what it returns. This is typically provided in a format like JSON Schema.
*   **Execute tools:** The assistant can ask the server to execute a tool with a given set of arguments.

This protocol allows for a clean separation between the AI assistant and the tools it uses. New tools can be developed and deployed on an MCP server without needing to modify the assistant itself.

## 5.2. How Cline Uses MCP

Cline has built-in support for MCP, which allows it to connect to MCP servers and use the tools they provide.

*   **MCP Hub:** Cline has an "MCP Hub" where users can add and manage their connections to MCP servers. The logic for this is in `src/services/mcp/McpHub.ts`.
*   **`useMcpTool`:** Cline has a generic `useMcpTool.ts` that can be used to execute any tool on a connected MCP server. When the LLM wants to use a tool from an MCP server, it calls the `useMcpTool` with the name of the MCP server and the name of the tool to use.
*   **Dynamic Tool Discovery:** When Cline connects to an MCP server, it fetches the list of available tools and their schemas. This information is then provided to the LLM in the system prompt, so that the LLM knows what new tools are available.

## 5.3. Example Workflow

Here's an example of how Cline might use MCP to interact with a Jira server:

1.  A user has an MCP server running that exposes tools for interacting with Jira (e.g., `create_ticket`, `get_ticket_status`).
2.  The user adds this Jira MCP server to their Cline configuration.
3.  When the user starts a new task, Cline connects to the Jira MCP server and gets the schemas for the `create_ticket` and `get_ticket_status` tools.
4.  This information is added to the system prompt.
5.  The user asks: "Create a Jira ticket for a bug in the login page."
6.  The LLM, knowing about the `create_ticket` tool, returns a tool call to `useMcpTool`, specifying the Jira server and the `create_ticket` tool, along with the necessary arguments (e.g., `project`, `title`, `description`).
7.  Cline's `ToolExecutor` executes the `useMcpTool`, which in turn makes a request to the Jira MCP server to create the ticket.
8.  The MCP server creates the ticket in Jira and returns the ticket ID.
9.  This result is passed back to the LLM, which can then inform the user that the ticket has been created.

MCP is a powerful mechanism for extending the capabilities of Cline. By allowing users to connect their own custom tools, it makes Cline a highly adaptable and versatile AI assistant.
