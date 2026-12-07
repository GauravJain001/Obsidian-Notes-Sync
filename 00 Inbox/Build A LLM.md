Tags: #ai #llm #generative-ai #project

Excalidraw Link  -- [[Build a LLM Canvas]]

TO Actually BUILD A LLM
1. I need to learn Pytorch
2. Learn How to Code Transformer
3. Figure out how to actually do the training
4. How to do Evaluation on Benchmarks

Earlier NLP Models were trained for one specific task but modern LLM can do a wide variety of NLP tasks

Generative AI -> is DL + LLM + Multi Modal Models



What are top LLM applications -> as brain , orchestrator
1. as agents (harness)
2. automations
3. workflows

## Stages of Building a Large Language Models

Majorly two stages in building an LLM 
1. Pretraining -> training your model on large amount of data
2. Finetuning -> Refinement by training model on narrower or task specific datasets

List of Data Sources
- Common Crawl
- Web Text 2
- Wikipedia

LLM is a token prediction machine it was trained to predict the next token but LLM were good at other tasks also Sentiment Analysis , Question Answering etc.

Pretraining -> raw unlabeled data is used
and you get a foundational model
Fine tuning -> labeled data

Finetuning is further divided into two types
1. instruction finetuning -> here the data contains instructions, answer pair
2. classification finetuning -> here the dataset contains text and labels

`Pre Training gives us an autocomplete engine (foundational model) but it is still not a chat bot for that you need to do preference alignment and Finetuning it will only work if you give it a document and tell it to predict next token `


Autoregressive Models -> predict next token by looking at previous token and then the predicted token along with the previous tokens is used to predict the next token and this loop continues


## Glossary
LLM -> is a neural network that is trained to predict next word of a sequence

Tokenization -> is the process of breaking down a text into token

Token -> smallest terms from which you can derive meaning from

Vector -> a vector is a quantity with magnitude and direction and it measures the meaning of tokens closely related terms are grouped together in an n dimensional plane and terms with opposite meaning are  far apart in the n dimensional plane (vectors are basically coordinates similar vector will be nearer and opposite meaning vector will be farer)
