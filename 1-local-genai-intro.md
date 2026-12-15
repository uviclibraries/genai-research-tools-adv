---
layout: default
title: 1 - Local GenAI - Getting Started
nav_order: 5
parent: Workshop Activities
customjs: http://code.jquery.com/jquery-1.4.2.min.js
--- 

# GPT4All on Your Laptop & Test It
<img src="images/1-gpt4all-animation.gif" style="float:right;width:520px;" alt="GPT4All in action!">
If you have any questions or get stuck as you work through this GPT4All exercise, please ask the instructor for assistance.  Have fun!

## Test GPT4All's Accuracy & Speed
1. Before we can start testing, we need to tell GPT4All that we want to use the _Llama 3 Instruct_ model:
  - Click on the **Choose a model...** drop down box at the middle top of the window.
  - Select **Llama 3.2 8B Instruct** model. Depending on the speed of your laptop it should take between take 10 to 60 seconds for the model to finish loading.
<img src="images/1-select-model.png" style="width:800px;" alt="Select the large language model you want to use."><br>
3. Let's test _GPT4All & Llama 3 Instruct_ with a generic prompt to start with. Copy and paste the following text into the Send a Message field and review the results:<br>
```Why would someone want to attend the University of Victoria in Canada? Why might the university not be a good fit for someone? Provide citations.```<br>
<img src="images/1-first-prompt2.png" style="width:800px;" alt="First prompt">
  - How reasonable do the results look to you?
  - Do you notice any significant omissions from the "not be a good fit" section? Housing availability? Cost of living?
3. Now let's test GPT4All with something you know a lot about:
- For Example, personal questions might be a good place to start if there was enough information on the public internet for the language models to train on: ```What is Rich McCue from the University of Victoria known for?```
> Make sure to ask a question or two of your own, keeping in mind that it's best to ask about a topic that you know a lot about so that you can evaluate the accuracy of the results! 
> - Maybe a question about your home town?
> - Or a question about a recent research project that you've completed?
  
## Install and Test Another Language Model
Let's try installing a second Language Model so that we can compare the results of the questions you've asked the _Llama 3 Instruct_ model with another model: 
1. On the left navigation bar click on the green **Models** button.
2. Click on the gree **Add Model** button on the top right of the screen.
<img src="images/1-other-models.png" style="width:8000px;" alt="Download new Models">
4. Scroll to find the **Nous Hermes 2 Mistral DPO** model, and then click on the green **Download** button to the right of the model description.
> _Note: The download is quite large at 4.3GB so it may take a while for it to download. For this model, GPT4All recommends that your computer have at least 8GB of memory for your computer to run the model at a reasonable speed._ If you have any questions about this please ask your instructor.
4. Once the model has finished downloading, click on the green **X** in the top right to close the "Discover and Download Models" window.
5. Before we can start testing the new model, we need to tell GPT4All that we want to use the _Nous Hermes 2 Mistral DPO_ model:
  - Click on the **Choose a model...** drop down box at the middle top of the window.
  - Scroll down a ways and select **Nous Hermes 2 Mistral DPO** model. Depending on the speed of your laptop it should take between take 10 to 60 seconds for the model to finish loading.
3. Let's test _GPT4All & Nous Hermes 2 Mistral DPO_ with a generic prompt to start with. Copy and paste the following text into the Send a Message field and review the results:<br>
```Why would someone want to attend the University of Victoria in Canada? Why might the university not be a good fit for someone? Provide citations.```<br>
<img src="images/1-first-prompt2.png" style="width:800px;" alt="First prompt">
  - How reasonable do the results look to you?
  - Do you notice any significant omissions from the "not be a good fit" section? 
  - Are there any major differences from the _Llama 3 Instruct_ response? Is there any mention of **Cost of living or Housing availability**?
3. Now let's test the _Nous Hermes 2 Mistral DPO_ model with something you know a lot about:
- For Example, personal questions might be a good place to start if there was enough information on the public internet for the language models to train on: ```What is Rich McCue from the University of Victoria known for?```
> Make sure to ask a question or two of your own, keeping in mind that it's best to ask about a topic that you know a lot about so that you can evaluate the accuracy of the results! 
> - Maybe a question about your home town?
> - Or a question about a recent research project that you've completed?

[NEXT STEP: GenAI for Local Documents](2-local-docs.html){: .btn .btn-blue }
