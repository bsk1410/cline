# 3. Roo-Code Tool Use

Like its predecessor `cline`, Roo-Code has the ability to use tools to interact with the developer's environment. This is a core part of its agentic capabilities, allowing it to perform actions like reading and writing files, running terminal commands, and more.

## 3.1. Tool Execution

The mechanism for tool execution in Roo-Code is expected to be very similar to `cline`. It likely involves a `ToolExecutor` class that is responsible for dispatching tool calls from the LLM to the appropriate tool implementation.

The general workflow is:

1.  The LLM decides to use a tool and returns a tool call in its response.
2.  The application receives the tool call and passes it to the `ToolExecutor`.
3.  The `ToolExecutor` finds the corresponding tool and executes it with the provided arguments.
4.  The output of the tool is returned to the LLM to inform its next step.

## 3.2. Available Tools

The tools available to Roo-Code are likely to be very similar to the ones in `cline`. Based on the file structure and dependencies, we can infer the presence of the following tools, likely located in a `src/core/tools/` or similar directory:

*   **File I/O:** Tools for reading, writing, and editing files.
*   **Terminal:** A tool for executing shell commands.
*   **Browser Automation:** Tools for controlling a web browser.
*   **Code Analysis:** Tools for listing code definitions and searching for text.
*   **MCP:** A tool for using tools from an MCP server.

## 3.3. New and Enhanced Tools

The Roo-Code `README.md` mentions some new features that may be implemented as new tools or enhancements to existing tools:

*   **Message Queueing:** This might not be a tool in itself, but rather a feature of the task management system that allows the user to queue up multiple messages while the AI is working.
*   **Custom Slash Commands:** This is a powerful new feature that allows users to create their own custom commands. This is likely implemented through a new set of tools and a UI for managing the custom commands.
*   **Enhanced Gemini Tools:** The `README.md` mentions "Google Search grounding capabilities" for Gemini models. This suggests that there may be a new tool that allows the Gemini models to perform Google searches to get up-to-date information.

These new features show that Roo-Code is not just a simple fork of `cline`, but is actively being developed with new and innovative features. The core tool-using architecture, however, is likely to be very similar to `cline`, providing a solid foundation for these new capabilities.
