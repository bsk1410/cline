# 4. Cline LLM Interaction

Cline is designed to work with a variety of Large Language Models (LLMs) from different providers. This is achieved through a flexible API layer that abstracts away the differences between the various LLM APIs.

## 4.1. API Providers

The logic for interacting with the different LLM providers is located in the `src/api/providers/` directory. Each provider has its own file that implements a common interface.

Some of the supported providers include:

*   `anthropic.ts`
*   `openai.ts`
*   `gemini.ts` (Google Gemini)
*   `bedrock.ts` (AWS Bedrock)
*   `ollama.ts` (for running local models)

This modular approach makes it easy to add support for new LLM providers in the future.

## 4.2. Prompt Construction

The quality of the prompt is crucial for getting good results from an LLM. Cline has a sophisticated system for constructing prompts that provide the LLM with the necessary context and instructions.

*   **System Prompt:** The system prompt is the initial instruction that tells the LLM how to behave. It sets the persona of the AI (e.g., "You are an expert software engineer") and explains how to use the available tools. The system prompts can be found in `src/core/prompts/system.ts`.
*   **User Query:** The user's query is included in the prompt.
*   **Context:** As described in the [Context Management](./02-context-management.md) document, the prompt is augmented with relevant code snippets from the user's codebase.
*   **Conversation History:** The history of the conversation is also included in the prompt, so that the LLM can understand the full context of the user's request.

## 4.3. Response Streaming

To provide a responsive user experience, Cline streams the responses from the LLM back to the UI in real-time.

*   **Server-Sent Events (SSE):** Many of the LLM providers support streaming responses using Server-Sent Events. The API provider implementations in `src/api/providers/` are responsible for handling these streaming responses.
*   **gRPC Streaming:** The streamed response from the LLM is then streamed from the Extension Host to the Webview UI using gRPC's server-streaming capabilities. This allows the UI to update with the response as it is being generated.

## 4.4. Cost and Token Tracking

Cline helps users keep track of their API usage by tracking the number of tokens used and the estimated cost of each request.

*   **Token Counting:** Before a request is sent to the LLM, the number of tokens in the prompt is calculated. After the response is received, the number of tokens in the response is also counted.
*   **Cost Estimation:** Based on the model being used, the cost of the request is estimated and displayed to the user. This logic can be found in `src/utils/cost.ts`.

This detailed approach to LLM interaction allows Cline to be a powerful and flexible AI assistant, while also providing users with the information they need to manage their API usage.
