---
lab:
  title: Explore a simple AI agent
  description: Use an AI agent to chat about AI concepts.
  duration: 15
  level: 100
  islab: false
---

# Explore a simple AI agent

In this lab, you'll use a simple AI agent named **Ask Anton** to chat about AI concepts. The goal of this exercise is not to learn how to *build* an AI agent, but to familiarize yourself with some common features of AI solutions - in particular AI agents that support chat-based interactivity.

To complete this lab, you need a modern browser on a computer with sufficient hardware resources to load and run the model used by the AI agent app. On older or low-spec computers, the app may run very slowly or experience errors.

> **Minimum spec**<br/>If your computer does not meet these requirements, the AI model may not run successfully. However, the app does support a failsafe *Basic* mode in which no model is used; which provides simpler, but faster responses.<br/>
>
> - 64-bit CPU, 8 cores
> - GPU (recommended)
> - 8+ GB system RAM (16 GB recommended)
> - Enough storage to cache ~300MB–800MB model assets
> - Latest Chrome / Edge / Firefox with WASM SIMD enabled/available (WebGPU support is recommended; a WASM-based fallback is provided)
> - Audio hardware (mic and speaker) required for speech functionality<br/><br/>In the interests of setting realistic expectations, the small language model used in the app does not match the capabilities of a frontier AI model, and the performance of the application is likely to be subsantially slower than cutting edge AI assistants like Microsoft Copilot. These definciencies are deliberate tradeoffs to allow the use of a local model with no requirement for a cloud subscription or locally installed application.

This exercise should take approximately **15** minutes to complete.

## Open the Ask Anton AI agent

**Ask Anton** is a simple example of an AI agent that provides a chat interface for learning about AI concepts.

> **Note**: Ask Anton is provided solely as a simple example of a chat-based agent for this exercise. It is not a component of the Microsoft Learn or AI Skills Navigator platform, nor is it a supported Microsoft product or service.<br><br>If your browser supports WebGPU, Ask Anton uses the *Microsoft Phi 4 Mini* model running on your computer's GPU. If not, the model runs on CPU - with reduced response-generation quality. If *that* fails, a basic mode with no model and responses retrieved from a built-in knowledge base is activated. Performance may vary depending on the available memory in your computer and your network bandwidth to download the model.<br/><br/>In the interests of setting realistic expectations, the small language model used in the app does not match the capabilities of a frontier AI model, and the performance of the application is likely to be subsantially slower than cutting edge AI assistants like Microsoft Copilot. These definciencies are deliberate tradeoffs to allow the use of a local model with no requirement for a cloud subscription or locally installed application.

1. In a web browser, open the **[Ask Anton](https://aka.ms/ask-anton){:target="_blank"}** at `https://aka.ms/ask-anton`.
1. Wait for the model to download and initialize.

   ![Screenshot of the Ask Anton loading page.](./media/ask-anton-01.png)

    The first time you download a model, it may take several minutes depending on your browser, computer, and network bandwidth. Once downloaded, the model is cached; so subsequent loads will be faster.

    If the model takes a long time to load, you can cancel and start in Basic mode. You can switch between available modes at any time in the main application user interface.

    > **Tip**: After the app has initialized, on older or low-spec devices, you may experience slow performance. If this happens, switch to Basic mode.

## Chat with the model

1. When the model is ready, use the chat interface to enter questions related to AI concepts.

   ![Screenshot of the Ask Anton chat interface.](./media/ask-anton-02.png)

    Start by using some of the sample prompts in the user interface, then try some of your own. Some suggestions include:

    - `What's the relationship between machine learning and artificial intelligence?`

    - `What is responsible AI?`

    - `Find me details of considerations for building generative AI solutions on Azure.`

1. Continue to chat with the agent, bearing in mind the following guidelines:
    - You can use the **Voice input** button to talk to the agent instead of typing (if supported by your browser).
    - You can use the links after each response to learn more.
    - Responses may be slow - particularly in *CPU mode*. You can stop a response generation at any point.
    - You can use follow-up questions - the model will "remember" the conversation context. However, small models have small *context windows* - which sometimes makes them behave as if they have a short attention span!
    - Responses from AI may not always be accurate. In this application, the responses are *grounded* in a knowledge base; but generative AI models (particularly small ones like the ones used in this app) can give incorrect responses.

## Understand the architecture

So how does Ask Anton work?

At a high-level, the process can be broken down into six steps.

   ![Diagram of the high-level Ask Anton architecture.](./media/ask-anton-03.png)

1. You submit a question in the form of a *prompt*.
1. The app extracts keywords from your prompt and uses them to query a knowledge base. The knowledge base for this app is stored in a file named [index.json](https://microsoftlearning.github.io/ai-apps/ask-anton/index.json){:target="_blank"}, loaded locally in your browser. More scalable, production-ready agents tend to have more comprehensive knowledge stores!
1. The query returns text from the knowledge store that provides contextual information that will help answer the question you asked.
1. The agent submits a message to the language model. The message consists of:
    - A *system prompt* containing instructions for how the model should format its response.
    - The contextual information returned by the query.
    - Your original question.
1. The language model generates an answer to your question, using the contextual information from the knowledge store to *ground* its response.
1. The agent responds to the chat conversation with the response.

This architecture reflects how many production-level AI agents are designed. It's based on a general pattern referred to as *retrieval-augmented generation* (RAG) in which the agent *retrieves* contextual information from a knowledge store, uses it to *augment* the original user prompt, which is sent to a language model to *generate* a response.

Additionally, the agent uses the Model Context Protocol (MCP) to access a *tool* that searches Microsoft Learn documentation when the prompt is interpreted as a request to search for information, or when no context is found in the index.

> **Note**: The performance and quality of the small language model (SLM) responses in this browser-based application are not representative of the results that can be achieved with state-of-the-art large language models (LLMs) on Microsoft Foundry. If you have access to an Azure subscription in which you can create a project (with *key-based* authentication) and deploy a model, you can compare for yourself - check out the [Azk Anton](https://aka.ms/azk-anton) app; which is a Foundry-based implementation of the Ask Anton agent.

## Summary

In this exercise, you explored a sample AI agent. The agent's functionality is limited, and does not reflect the kind of performance or capabilities you can expect in a production quality agent; but it should serve to show a simple example of how AI can support chat-based interactions.
