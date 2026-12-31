---
lab:
  title: Explore AI-assisted coding
  description: Use an AI model to generate code.
  duration: 15
  level: 100
  islab: true
---

# Explore AI-assisted coding

![Image of Anton.](./media/anton-icon.png)<br/>**Hi, I'm Anton.**<br/>I'll be here to help you with hints and tips as you work through this lab.

If you want more interactive help, you can chat with me in the *[Ask Anton](https://aka.ms/choose-anton){:target="_blank"}* app.

<details>
<strong><i><a href="https://aka.ms/choose-anton" target="_blank">Ask Anton</a></i></strong> is a generative AI agent that can answer questions about AI concepts and Microsoft Foundry technologies. It's available in two versions at <code>https://aka.ms/choose-anton</code>:
<ul>
<li><strong>Azure-based</strong>: Best experience <i>(requires an Azure subscription and deployment of a model in a Foundry project)</i>.</li>
<li><strong>Browser-based</strong>: Use a small language model in your browser <i>(reduced functionality - may be slow or work only in "basic" mode in older/lower-spec devices)</i>.</li>
</ul>
<blockquote><i>Ask Anton is <u>not</u> a supported Microsoft product or a component of Microsoft Learn or AI Skills Navigator.</i>
</blockquote>
</details>
<hr/>

In this exercise, you'll use a simple browser-based Python editor with integrated AI chat support to analyze and generate code.

To complete this exercise, you need a modern browser on a computer with sufficient hardware resources to load and run the models used by the *Code AId* app. On older or low-spec computers, the app may run very slowly or experience errors.

> **Minimum spec**<br/>If your computer does not meet these requirements, the AI model may not run successfully.<br/><br/>In the interests of setting realistic expectations, the small language model used in the app does not match the capabilities of a frontier AI model, and the performance of the application is likely to be subsantially slower than professional tools like Visual Studio Code. These definciencies are deliberate tradeoffs to allow the use of a local model with no requirement for a cloud subscription or locally installed application.
>
> - 64-bit CPU, 8 cores
> - GPU (recommended)
> - 8+ GB system RAM (16 GB recommended)
> - Enough storage to cache ~300MB–800MB model assets
> - Latest Chrome / Edge / Firefox with WASM SIMD enabled/available (WebGPU support is recommended; a WASM-based fallback is provided)

This exercise should take approximately **15** minutes to complete.

## Use AI to generate code

Let's start by using an AI assistant to write code.

1. In a web browser, open the **[Code AId](https://aka.ms/code-aid){:target="_blank"}** app at `https://aka.ms/code-aid`.
1. In the **AI Assistant** pane, use the **Load AI model** button to load the AI model. Wait for it to download and initialize.

    The first time you download a model, it may take several minutes depending on your browser, computer, and network bandwidth. Once downloaded, the model is cached; so subsequent loads will be faster. When ready, the Code AId app looks like this:

    ![Screenshot of the chat playground.](./media/code-aid.png)

    > ![Image of Anton.](./media/anton-icon.png)<br>**Tip**: You can switch between *light* and *dark* themes using the &#x263E; button at the top right.

1. In the **AI Assistant** pane, enter the following prompt:

    ```
   Write code for a "Bill Splitter" script that prompts the user for a bill total and the number of people splitting it, and calculates the amount each person should pay.
    ```

1. Review the response, which should include some generated code.

    ![Screenshot of a prompt and response.](./media/generated-code.png)

    > ![Image of Anton.](./media/anton-icon.png)<br>**Note**: The specific response may vary.

1. In the response, under the generated code, use the **Apply** button to accept the suggested code and copy it to the code editor.
1. Use the **&#9655; Run** button to run the code in the terminal pane, and enter the appropriate prompts to split a bill amount of 100 between 5 people.

    ![Screenshot of a code being run in the terminal.](./media/code-run.png)

    > ![Image of Anton.](./media/anton-icon.png)<br>**Tip**: If the code fails, prompt the AI assistent with a description of the problem and ask it to fix it.

1. In the **AI Assistant** pane, enter the following prompt:

    ```
   Add exception handling that displays an appropriate message if the user enters a non-numeric value or a value of 0 for either variable.
    ```

1. Review the response and apply the code changes. Then run the updated code a few times, testing it with invalid values.

    ![Screenshot of a code with exception handling being run in the terminal.](./media/exception-handling.png)

1. In the **AI Assistant** pane, enter the following prompt:

    ```
   Explain the code to help me understand how it works.
    ```

1. Review the response, which should explain the code.

## Summary

In this exercise, you explored an AI-assisted coding environment and used it to generate, modify, and explain code.

The examples used in this exercise are simple, but show how AI assistence can help software developers write and analyze code. More comprehensive AI-assisted coding support is available in [GitHub Copilot](https://github.com/features/copilot){:target="_blank"}, which is available as a standalone application, a command line tool, or integrated into Visual Studio Code.

> ![Anton avatar.](./media/anton-icon.png)<br/>If you used the [*Ask Anton*](https://aka.ms/choose-anton){:target="_blank"} app during this lab, we'd love you to [tell us about your experience with it](https://forms.office.com/r/fC0ndfBQeK){:target="_blank"}!
