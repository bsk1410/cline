# 3. Cline Tool Use

One of the key features of Cline is its ability to use tools to interact with the developer's environment. This allows it to perform a wide range of tasks, from reading and writing files to running terminal commands and automating the browser.

## 3.1. Tool Executor

The core of Cline's tool-using capability is the `ToolExecutor`. This component is responsible for taking a tool call from the LLM and executing the corresponding tool.

*   **Source Code:** The `ToolExecutor` is defined in `src/core/task/ToolExecutor.ts`.
*   **How it Works:**
    1.  The LLM returns a response that includes a tool call, specifying the name of the tool to use and the arguments to pass to it.
    2.  The `ToolExecutor` receives this tool call.
    3.  It looks up the corresponding tool in a registry of available tools.
    4.  It executes the tool with the provided arguments.
    5.  It returns the output of the tool to the LLM, so that the LLM can use the results to inform its next step.

## 3.2. Available Tools

Cline has a rich set of built-in tools that allow it to perform a variety of software development tasks. The implementations of these tools can be found in the `src/core/tools/` directory.

Here are some of the key tools:

### File I/O

*   **`readTool.ts`:** Reads the contents of a file.
*   **`writeTool.ts`:** Writes content to a file, creating the file if it doesn't exist.
*   **`editTool.ts`:** Applies a diff to an existing file, allowing for targeted edits.

### Terminal

*   **`bashTool.ts`:** Executes a command in the system's shell. This is a very powerful tool that allows Cline to do things like install packages, run build scripts, and start servers. For security, the user must approve every command before it is executed.

### Browser Automation

*   **`browserActionTool.ts`:** Performs actions in a headless browser, such as navigating to a URL, clicking elements, and taking screenshots. This is implemented using `puppeteer-core`.

### Code Analysis

*   **`listCodeDefinitionNamesTool.ts`:** Uses `tree-sitter` to list the names of all the functions, classes, and other definitions in a file.
*   **`grepTool.ts`:** Performs a text search across the workspace. This is implemented using `ripgrep`, a very fast command-line search tool.

### Other Tools

*   **`askQuestionTool.ts`:** Allows the AI to ask the user a clarifying question and wait for a response.
*   **`useMcpTool.ts`:** Allows the AI to use a tool from an MCP (Model Context Protocol) server.

## 3.3. Tool Security

Allowing an AI to execute commands on a user's machine is a significant security risk. Cline addresses this by requiring the user to approve every tool call before it is executed. When the AI wants to use a tool, it presents the tool call and its arguments to the user in the UI. The user can then choose to approve or deny the request. This "human-in-the-loop" approach provides a safe way to explore the power of agentic AI.
