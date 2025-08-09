# 4. Roo-Code LLM Interaction

Roo-Code's interaction with Large Language Models (LLMs) is managed through a flexible and extensible API layer. This allows it to support a wide range of models from different providers, and to construct detailed, context-rich prompts.

## 4.1. API Providers

Roo-Code supports a variety of LLM providers through a modular API layer. The provider implementations are likely located in a directory similar to `src/api/providers/` from the original `cline` repository.

Based on the `package.json` dependencies, Roo-Code supports:

*   Anthropic
*   OpenAI
*   Google Gemini
*   AWS Bedrock
*   Ollama (for local models)
*   and others...

Each provider has its own implementation that adapts the specific API of that provider to a common interface used by the rest of the application.

## 4.2. Prompt Construction

The construction of the prompt is a critical part of the LLM interaction. The `ContextProxy` (described in [02-context-and-indexing.md](./02-context-and-indexing.md)) is responsible for assembling the prompt.

The prompt typically includes:

*   **System Prompt:** A set of initial instructions that defines the AI's persona and how it should behave. Roo-Code's "Custom Modes" feature allows for different system prompts to be used for different tasks.
*   **Conversation History:** The previous messages in the conversation.
*   **User Query:** The user's most recent question or instruction.
*   **Context:** Code snippets and other information retrieved from the codebase, as well as any context explicitly provided by the user.

## 4.3. Response Streaming

Roo-Code streams responses from the LLM to the UI in real-time to provide a responsive user experience.

*   **Provider-Level Streaming:** The individual API provider implementations are responsible for handling the streaming responses from the LLM APIs, which are often sent using Server-Sent Events (SSE).
*   **IPC Streaming:** The streamed response is then sent from the Extension Host to the Webview UI over the IPC channel, which supports streaming.

## 4.4. Gemini Tools and Google Search

The Roo-Code `README.md` mentions "Enhanced Gemini Tools" with "Google Search grounding capabilities." This is a significant addition that allows the Gemini models to access real-time information from the web.

This is likely implemented as a new tool that:

1.  Is available only to Gemini models.
2.  Takes a search query as an argument.
3.  Uses a library like `axios` to make a request to the Google Search API.
4.  Returns the search results to the LLM.

This feature makes Roo-Code even more powerful, as it allows the AI to answer questions and solve problems that require up-to-date information that is not present in the local codebase.
