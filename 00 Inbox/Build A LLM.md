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


## A gentle introduction to Transformers

Transformer -> a deep neural network architecture

1. tokenization -> words are converted into token (numbers) 
2. word embedding -> tokens are converted into vectors (these are static embedding they will be same every time for each token example -> bank will always have the same embedding no matter the context whether it is a river bank or money bank)
3. positional encoding -> this add positional data to embedding (it tells where this word appears in the sequence) (in models like gpt-2 and gpt -3 positional encoding is basically element wise addition )

Traditional transformer uses a sine and cosine formulae to calculate positional encoding and then do element wise addition but in models like gpt-2 and gpt-3 they use a look-up table (like it is used for word embedding and it is updated in backpropagation)

#### Inference Flow

1. **Encode once:** The entire input sentence is fed into the encoder in parallel. The encoder produces its final latent representation (one contextual vector per input token) and **saves it in memory**.
    
2. **Decode in a loop:**
    
    - **Step 1:** Decoder takes `<START>` + the saved encoder representation $\rightarrow$ predicts Token 1.
        
    - **Step 2:** Decoder takes `<START>, Token 1` + the **exact same saved encoder representation** $\rightarrow$ predicts Token 2.
        
    - **Step $N$:** Repeats until the decoder outputs `<END>`

what basically happens in self attention calculation
1. we get the final embedding vectors for the tokens (vectors of n dimensions)
2. query -> what context i am looking for, key -> what context do i offer
3. the token for which we want to find attention score is the query and all the previous tokens are key
4. then query * key (dot product) gives us how similar they are
5. then to find the value we dot product the similarity score to all the previous token vectors and finally add all the new vectors 
6. you do not multiply raw embedding of tokens directly to similarity score `(k*q)` but the value vector (v) is multiplied to similarity score
7. and this is the final output (the context aware representation of your token)

### The 3 vectors in order:

1. **$X$ (Input Embedding):** The raw word vector entering the layer.
    
2. **$V$ (Value):** Created upfront right alongside $Q$ and $K$ ($V = X \cdot W_V$). Think of it as a **filtered version of $X$** that only holds the useful meaning this word wants to share.
    
3. **$Z$ (Attention Output):** The **final output**—made by taking the weighted average of all those **$V$** vectors

- **Query:** \(q_t = x_t W_Q\)
- **Key:** \(k_t = x_t W_K\)
- **Value:** \(v_t = x_t W_V\)
## Glossary
LLM -> is a neural network that is trained to predict next word of a sequence

Tokenization -> is the process of breaking down a text into token

Token -> smallest terms from which you can derive meaning from

Vector -> a vector is a quantity with magnitude and direction and it measures the meaning of tokens closely related terms are grouped together in an n dimensional plane and terms with opposite meaning are  far apart in the n dimensional plane (vectors are basically coordinates similar vector will be nearer and opposite meaning vector will be farer)

**Self-Supervised Learning**

> A training method where the model creates its own "answer key" directly from raw, unlabeled data—usually by hiding part of the input and trying to predict it. Because the real answer is already sitting right there in the text, the model automatically checks its guess, measures the error (loss), and updates itself—no human labeling required.

```
**The intuition:** Think of it like endless fill-in-the-blank practice. Given _"Et tu, ___"_, the model predicts _"Brutus"_. If it guesses _"Caesar"_, it immediately sees it was wrong from the original text and adjusts its weights so it gets closer next time.
```
**Attention**

> A mechanism that lets every token in a sentence look at all the other tokens and dynamically decide which ones matter most for understanding its meaning in _that specific context_. It assigns higher weights (focus) to relevant words and ignores the noise.

```
**The intuition:** A word's base vector is static, so _"bank"_ starts with the same meaning everywhere. Attention looks at the surrounding words—if it sees _"river"_, it shifts _"bank"_ toward geography; if it sees _"deposit"_, it shifts it toward finance.
```