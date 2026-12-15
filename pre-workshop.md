---
layout: default
title: Pre-Workshop Activities
nav_order: 2
---
## UVic Guidelines for Using Generative AI in Research
As a researcher it is very important that you carefully review UVic's guidelines for using [*Generative AI in research*](https://www.uvic.ca/research-innovation/strategic-initiatives/gen-ai-in-research/index.php){:target="_blank"}, which are based on Canada's [Tri-agency Artificial Intelligence guidelines](https://science.gc.ca/site/science/en/interagency-research-funding/policies-and-guidelines/use-generative-artificial-intelligence-development-and-review-research-proposals/guidance-use-artificial-intelligence-development-and-review-research-grant-proposals){:target="_blank"}.

## Pre-Workshop Videos & Activities
This workshop consists of a small amount of instruction so that most of the scheduled time can be devoted to interactive practice with various Generative AI (GenAI) tools. This allows participants to learn to use key features of these GenAI tools for research purposes and indirectly for general productivity. Some of the GenAI tools included in the active learning portion of the workshop are:
- [Microsoft CoPilot](https://copilot.microsoft.com/){:target="_blank"} (UVic licensed) (general purpose)
- [Google Gemini](https://gemini.google.com/){:target="_blank"} (general purpose)
- [Claude](https://claude.ai/new){:target="_blank"} (general purpose)
- [ChatGPT](https://chat.openai.com/){:target="_blank"} (general purpose)
- [NotebookLM](https://notebooklm.google/){:target="_blank"} (general purpose)

Please install GPT4All on your laptop and download a model onto it by following these instructions before coming to the workshop to allow enough time in the workshop for learning key features of local GenAI tools. 
## Installing GPT4All on Your Laptop

Let's get started installing and using GPT4All for basic tasks!

1. **Download GPT4All** onto your laptop. Please select the link for your operating system:
- [Mac Download](https://gpt4all.io/installers/gpt4all-installer-darwin.dmg){:target="_blank"}
<br>-OR-
- [Windows Download](https://gpt4all.io/installers/gpt4all-installer-win64.exe){:target="_blank"}
8. **Install GPT4All** on your laptop:
- **Mac Install**:
  - After downloading the installer, double-click on it.
  - Next, double-click on the _gpt4all-installer-darwin_ file and follow the installation instructions.
  - If you have any problems with the installation process, please ask your instructor for assistance.
- **Windows Install**: 
  - After downloading the installer, double-click on it.
  - Next, double-click on the _gpt4all-installer-win64_ file and follow the installation instructions.
  - If you have any problems with the installation process, please ask your instructor for assistance.

## Install a Language Model into GPT4All
Now we have _GPT4All_ installed on your laptop, we need to install a large language model before you can start asking it questions. There are a dozen or more models to choose from, but for now, we'll install one of the best overall models (as of Summer 2024) which is the _Llama 3 Instruct_ model. 
<img src="images/1-find-models.png" style="float:right;width:280px;" alt="Find Models button">
1. Click on the green **Find models** button to the right of the windows.
2. Take a look at all the models available to download, and then click on the green **Install** button beside the _Llama 3.2 8B Instruct_ model description.
> _Note: The download is quite large at 4.3GB so it may take a while for it to download. For this model, GPT4All recommends that your computer have at least 8GB of memory for your computer to run the model at a reasonable speed._ If you have any questions about this please ask your instructor.
4. Once the model has finished downloading, click on the green **Chats** button on the left navigation bar. Next, you can get down to business and start testing the language model's accuracy and speed during the workshop!

Next, to be ready to jump right into the interactive activities during the workshop, **please watch these short videos beforehand**:

- [Here's Why GPT4All Could Be A Real Game-Changer](https://www.youtube.com/watch?v=XNRcjdfkADI){:target="_blank"} (3 min)<br>
<iframe width="560" height="315" src="https://www.youtube.com/embed/XNRcjdfkADI" title="Here's Why GPT4All Could Be A Real GAME-CHANGER" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Tips for Creating Prompts  (based on [Coursera’s Google AI Essentials Course](https://www.coursera.org/learn/google-ai-essentials?utm_medium=sem&utm_source=gg&utm_campaign=B2C_NAMER_google-ai-essentials_google_FTCOF_learn_country-US-country-CA&campaignid=21236345441&adgroupid=159503076897&device=c&keyword=&matchtype=&network=g&devicemodel=&adposition=&creativeid=697863129536&hide_mobile_promo&gad_source=1&gclid=CjwKCAiAjKu6BhAMEiwAx4UsAiFKkeR7EzH8jO3pcyPpTKIoychc3t2hp3cZb17m8hoRmiWvRk2iWRoCvmwQAvD_BwE))

This tool is an example of a Large Learning Model (LLM), which describes AI models trained on large amounts of text to identify patterns between words, concepts, and phrases so that it can generate responses to user-generated prompts. Since LLMs depend on user inputs, a well-crafted prompt follows a framework: Task, Context, References, Evaluate, and Iterate.

1. Specify the Task
Clearly define what you want the AI to do, including:
Task: The specific action (e.g., writing an email, creating an image, summarizing a document).
Persona (if applicable): The expertise or perspective the AI should adopt.
Format (if applicable): How you want the output structured (e.g., bulleted list).

2. Provide Necessary Context
Include details that help refine the AI's focus, such as:
Objectives for the task.
Rules or guidelines.
Background information relevant to the request.

3. Include References (if applicable)
Provide examples or resources that illustrate the desired style, tone, and format. Use 2-5 high-quality examples.

4. Evaluate Your Output
Assess the quality of the AI-generated content based on:
Accuracy
Bias
Relevance
Consistency
Recognize that AI-generated content is a starting point, not a final product.

5. Iterate for Better Results
Refine your prompt based on the AI's output. This iterative process involves:
Providing an initial prompt.
Evaluating the response.
Adjusting the prompt based on effectiveness.
Effective prompting is about continuously improving your approach until the desired output is achieved.
AI can be a useful tool for increasing efficiency in your research. However, it is important to be aware of limitations and risks associated with using AI technology as described below (from Coursera’s Google AI Essentials Course).


## Harms, Biases, and Risks Associated with AI (from [Coursera’s Google AI Essentials Course](https://www.coursera.org/learn/google-ai-essentials?utm_medium=sem&utm_source=gg&utm_campaign=B2C_NAMER_google-ai-essentials_google_FTCOF_learn_country-US-country-CA&campaignid=21236345441&adgroupid=159503076897&device=c&keyword=&matchtype=&network=g&devicemodel=&adposition=&creativeid=697863129536&hide_mobile_promo&gad_source=1&gclid=CjwKCAiAjKu6BhAMEiwAx4UsAiFKkeR7EzH8jO3pcyPpTKIoychc3t2hp3cZb17m8hoRmiWvRk2iWRoCvmwQAvD_BwE))

AI can produce biased outputs due to data biases, leading to various harms:

- Allocative Harm: Withholding opportunities or resources, such as an AI denying a tenant application based on inaccurate risk assessments.

- Quality-of-Service Harm: Reduced performance for certain groups, exemplified by speech-recognition tech struggling with diverse speech patterns.

- Representational Harm: Reinforcement of stereotypes, like translation tools skewing gender in outputs based on input words.

- Social System Harm: Macro-level inequalities exacerbated by AI, such as harmful deepfakes.

- Interpersonal Harm: Technology misuse affecting personal relationships and individual agency, like pranks facilitated by smart devices.

- Drift and Knowledge Cutoff in AI: Drift refers to declining accuracy in AI predictions over time due to outdated training data, while knowledge cutoff indicates the last point when the model was trained. For instance, a model trained on 2015 data may not reflect current trends. Regular monitoring and updates are crucial to maintain AI reliability, as biases in new data and changes in societal behavior can contribute to drift.


[NEXT STEP: Introduction to Hands-On Activities](activities-intro.html){: .btn .btn-blue }
