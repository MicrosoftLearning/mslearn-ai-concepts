---
lab:
  title: Explore information extraction
  description: Use OCR and generative AI to extract information from documents.
  duration: 15
  level: 100
  islab: true
---

# Explore information extraction

![Image of Anton.](./media/anton-icon.png)<br/>**Hi, I'm Anton.**<br/>I'll be here to help you with hints and tips as you work through this lab, in which you'll use optical character recognition (OCR) and generative AI to extract information from receipts. The goal of this exercise is to explore for yourself how information extraction from documents involves an OCR process to detect text, and a field extraction stage to map specific text strings to field values.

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

To complete this lab, you need a modern browser on a computer with sufficient hardware resources to load and run the models used by the AI agent app. On older or low-spec computers, the app may run very slowly or experience errors.

> **Minimum spec**<br/>If your computer does not meet these requirements, the AI model may not run successfully. However, the app does support a failsafe *Basic* mode in which no model is used; which provides simpler, but faster responses.<br/>
>
> - 64-bit CPU, 8 cores
> - GPU (recommended)
> - 8+ GB system RAM (16 GB recommended)
> - Enough storage to cache ~300MB–800MB model assets
> - Latest Chrome / Edge / Firefox with WASM SIMD enabled/available (WebGPU support is recommended; a WASM-based fallback is provided)<br/><br/>In the interests of setting realistic expectations, the small language model used in the app does not match the capabilities of a frontier AI model, and the performance of the application is likely to be subsantially slower than cutting edge tools like Microsoft Foundry. These definciencies are deliberate tradeoffs to allow the use of a local model with no requirement for a cloud subscription or locally installed application.

This exercise should take approximately **15** minutes to complete.

## Extract information from images

A lot of information is held in digital format, including images that contain text - such as scanned documents or photographs. Let's explore an AI application that can help you extract text from images.

### Start the *Info Extractor* app

> If your browser supports WebGPU, the Information Extractor app used in this lab uses the *Microsoft Phi 4 Mini* model running on your computer's GPU. If not, the model runs on CPU - with reduced response-generation quality. If *that* fails, a basic mode with no model and responses retrieved using text processing and pattern matching is activated. Performance may vary depending on the available memory in your computer and your network bandwidth to download the model.

1. In a web browser, open the **[Information Extractor](https://aka.ms/info-extractor){:target="_blank"}** app at `https://aka.ms/info-extractor`.
1. Wait for the model to download and initialize.

    > ![Image of Anton.](./media/anton-icon.png)<br>**Tip**: The first time you download a model, it may take several minutes depending on your browser, computer, and network bandwidth. Once downloaded, the model is cached; so subsequent loads will be faster.<br><br>If the model is taking a long time to load, you can cancel and start in basic mode. You can switch between available modes at any time by using the *Use Generative AI* toggle.

1. While you're waiting for the model to initialize, in a new browser tab, download **[pcbs.zip](https://aka.ms/pcb-images){:target="_blank"}** from `https://aka.ms/pcb-images` and  **[receipts.zip](https://aka.ms/receipts){:target="_blank"}** from `https://aka.ms/receipts` to your local computer. You'll use the the app to extract information from the images in these archives.

1. Return to the browser tab containing the Information Extractor app, which should look similar to this:

    ![Screenshot of the Information Extractor app with an uploaded image.](./media/info-extractor-01.png)

    > ![Image of Anton.](./media/anton-icon.png)<br>**Tip**: You can switch between *light* and *dark* themes using the &#x263C; / &#x263E; toggle at the top right.

### Use OCR to read text in an image

Suppose you want to find information related to a piece of computer hardware or some other item with information printed on it. A first step might be to digitize the text so you can use it to look up details on the Internet or in an AI assistant. You can use an AI technique called optical character recognition (OCR) to "read" text in images.

1. In the Information Extractor app, after the model has initialized, ensure that **OCR/Read** is selected and that the sample business card image is loaded.
1. Run analysis on the sample image. When analysis is complete, view the text that has been extracted in the **Result** pane on the right.

    ![Screenshot of the Information Extractor app with an analyzed image.](./media/info-extractor-02.png)

1. Extract the downloaded **pcb-images.zip** archive in a local folder to see the files it contains. These files are images of printed circuit boards that contain text.
1. Upload any of the PCB images, and view it in the main content area of the app.
1. Run analysis on the uploaded image and review the results.

    ![Screenshot of the Information Extractor app with an analyzed PCB image.](./media/info-extractor-03.png)

1. Repeat the process to analyze the other PCB images you downloaded.

    > ![Image of Anton.](./media/anton-icon.png)<br>**Tip**: Try uploading any images that contain legible text. The OCR model used in the app is basic, so the quality of your results may vary!

### Extract fields from receipts

Now suppose you need to extract data fields from scanned receipts to help automate an expense claim solution. You can use OCR to identify text and its location in images, and then use a generative AI model to associate individual text values with specific data fields - such as company names, phone numbers, dates, amounts, and so on.

1. In the Information Extractor app, switch from the **OCR/Read** option to **Receipt Fields**.

    The user interface is rest and a sample image of a receipt is loaded. The pane on the right now includes a tab for **Fields** as well as the original **Results** tab.

1. Run analysis on the sample receipt image, and wait for the OCR and field extraction processes to complete.

    > ![Image of Anton.](./media/anton-icon.png)<br>**Tip**: Field extraction may take some time when using the AI model. Be patient!

    When the analysis is complete, the specific values associated with a receipt are identified by the field extraction process and listed in the **Fields** pane. The full OCR text results are in the **Result** tab.

    ![Screenshot of the Information Extractor app with an analyzed receipt.](./media/info-extractor-04.png)

1. Extract the downloaded **receipts.zip** archive in a local folder to see the files it contains.
1. Upload any of the receipt images, and view it in the main content area of the app.
1. Run analysis on the uploaded image and review the fields and results.
1. Repeat the process to analyze the other receipt images you downloaded (or a scanned receipt of your own).

## Summary

In this exercise, you explored how AI can be used to extract information from content using a combination of OCR and generative AI.

In Microsoft Foundry, the Content Understanding tool is a multimodal information extraction solution that you can use to analyze documents, images, audio files, and videos.

> ![Anton avatar.](./media/anton-icon.png)<br/>If you used the [*Ask Anton*](https://aka.ms/choose-anton){:target="_blank"} app during this lab, we'd love you to [tell us about your experience with it](https://forms.office.com/r/fC0ndfBQeK){:target="_blank"}!
