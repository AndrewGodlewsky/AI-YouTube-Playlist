# AI Fundamentals for Agents: LLMs, Context Windows, Embeddings, Vector DBs, LangChain, LangGraph, RAG, MCP & Prompt Engineering (Tech Corp Walkthrough)

## Metadata
- **Source:** Single-narrator educational YouTube explainer (creator unnamed in transcript)
- **Participants/speakers:** Single narrator
- **Original format:** Transcript (already cleaned — timestamps and sponsor reads removed)
- **Content type:** Zero-to-one explainer / conceptual deep dive with hands-on lab walkthroughs
- **Key topics:** LLM context-window mechanics and limits, token economics, embeddings & dimensionality, vector databases (scoring, chunk overlap), LangChain abstraction layer, agent-vs-LLM distinction, prompt engineering techniques, RAG pipeline, LangGraph stateful workflows (nodes/edges/state), MCP (Model Context Protocol)
- **Named entities:** ChatGPT, OpenAI (GPT, GPT-4, GPT-4.1, GPT-4.1 mini, GPT-3.5, "GPT-3 turbo"), Anthropic (Claude, Claude Opus 4, "Claude 3 Sonnet"), Google (Gemini, Gemini 2.5 Pro), xAI (Grok 4), transformer models, LangChain, LangGraph, MCP / Model Context Protocol, RAG, vector databases, Pinecone, ChromaDB, Sentence Transformers, all-MiniLM-L6-v2, NumPy, DuckDuckGo, Hugging Face, FastMCP, MemorySaver, RecursiveCharacterTextSplitter, create_react_agent, StateGraph, GDPR, SQL, MongoDB, GitHub, GitLab, Python, Tech Corp, TechDocs Inc.
- **Concepts/frameworks introduced:** Large language models / transformers; context window; tokens; embeddings; dimensionality; semantic search; vector database; scoring (similarity threshold); chunk overlap / chunking; LangChain (abstraction layer); LLM vs agent; prompt engineering (zero-shot, one-shot, few-shot, chain-of-thought); prompt templates; output parsers; chain composition (pipe operator); RAG (retrieval, augmentation, generation); LangGraph (nodes, edges, conditional edges, shared state, StateGraph); MCP (server, self-describing tool interfaces)

## Contents
- **Roadmap / intro** — what the video covers and its promise
- **LLM fundamentals** — transformers, training scale
- **Context window** — tokens, per-model limits
- **Context-window limitations** — Pi-digit and apple-farm examples
- **The 500 GB problem** — why context alone is not enough
- **Embeddings** — meaning as numbers
- **LangChain** — the abstraction layer; LLM vs agent; components
- **Lab: First AI API calls (OpenAI)** — environment → API call → tokens & cost
- **Lab: LangChain** — boilerplate reduction, multi-model, templates, parsers, chaining
- **Prompt engineering** — zero/one/few-shot, chain-of-thought
- **Lab: Prompt engineering**
- **Mid-course recap**
- **Vector databases** — embedding, dimensionality, scoring, chunk overlap
- **Lab: Semantic search engine (TechDocs Inc.)**
- **RAG** — retrieval, augmentation, generation
- **Lab: RAG pipeline**
- **LangGraph** — nodes, edges, shared state; compliance workflow
- **Lab: LangGraph research assistant**
- **MCP (Model Context Protocol)**
- **Lab: MCP**
- **Putting it all together** — Tech Corp outcomes and the future

---

## Roadmap / intro `[topic: video scope]`
A lot has been going on with AI over the past few years: prompt engineering, context windows, tokens, embeddings, RAG, VectorDB, MCPs, agents, LangChain, LangGraph, Claude, Gemini, and more. If you felt left out, this is the only video you'll need to catch up. The video assumes you know absolutely nothing and explains all these concepts through a single project, so by the end you go from zero to an overall understanding of everything going on with AI.

Order of topics: start with AI fundamentals, then RAG, VectorDB, LangChain, LangGraph, MCP, prompt engineering, and finally put it all together with the complete system.

## LLM fundamentals `[topic: large language models / transformers]` `[entity: ChatGPT, OpenAI, Anthropic, Google]`
When you ask an AI model a question, it's typically answered by a subset of AI called large language models (LLMs). LLMs got popular right around when ChatGPT was released in **late 2022**, when language models started getting larger in size because of their obvious performance benefits.

Popular LLMs — OpenAI's GPT, Anthropic's Claude [correction: transcribed "Cloud"], and Google's Gemini — are all **transformer models** trained on large sets of data. The size of training tokens can go up to **tens of trillions of tokens** used to train these models. Training data includes data from thousands of different domains like healthcare, law, coding, science, and more.

But when we work in "Tech Corp," the **500 GB of data** we have isn't part of the training data used to train the model. So to use LLMs to ask questions about Tech Corp's internal documents, we need the ability to pass data into the LLM. One way to pass data into the model is by adding it to the **conversation history**, which functions like short-term memory — during the conversation, all this context is kept in memory. This memory is called the **context window**.

## Context window `[topic: context window token limits]` `[entity: xAI Grok 4, Claude Opus 4, Gemini 2.5 Pro, GPT-4.1]`
Context windows are measured in **tokens**, which is roughly **three-fourths of a word** for English text. The context window is typically limited in size, and the upper limit varies by model:
- xAI Grok 4 [correction: transcribed "XAI Groc 4"]: **256,000 tokens**
- Anthropic's Claude Opus 4 [correction: transcribed "Cloud Opus 4"]: **200,000 tokens**
- Google's Gemini 2.5 Pro: **1 million tokens**

The total upper bound for how much context can be stored varies per model.

Model-size vs context tradeoffs:
- A lot of **nano, mini, and flash** models can have very small context windows of **2,000 to 4,000 tokens**, which amounts to about **1,500 to 3,000 words**.
- Bigger models like **GPT-4.1** and **Gemini 2.5 Pro** offer context windows up to **1 million tokens**, equivalent to roughly **7,500 words or 50,000 lines of code**.

Choosing the right model for the task matters:
- If you downloaded a novel in `.txt` format and wanted to change the script, choosing a model with a large context window would be best.
- If you're working on a small document and require very low latency (faster responses), using flash and nano variants would be best.

## Context-window limitations `[topic: practical memory limits]` `[example: Pi digits]` `[example: apple-farm counting]`
While the context window stores tokens in memory, there are practical limitations in how an LLM treats what's inside it. The current limitation in LLMs is: how much context can it hold at a given time? This varies model to model.

**Pi-digit analogy `[script: Pi memorization]`:** If I asked you to memorize the Pi digits and recite them, some of you might have a hard time committing that many numbers all at once — which is similar to how an LLM's context window works.
> 3.14159 2653589791

**Apple-farm example `[script: apple-farm word problem]`:** Another angle on memory in LLMs — say I asked you this question:
> Sally and Bob own an apple farm.
> Sally has 14 apples.
> Apples are often red.
> 12 is a nice number.
> Bob has no red apple, but he has two green apples.
> Green apples often taste bad.
> How many apples do they all have?

This might require you to think a little to get the final answer, which is **16**. That's because the context here includes information completely irrelevant to the question (counting total apples). The facts that apples are red or green, or how they taste, have nothing to do with the total number — because they either have the apple or they don't.

## The 500 GB problem `[topic: why context window alone is insufficient]`
Now that we grasp what the context window provides for Tech Corp's 500 GB of documents, an immediate problem appears: even the largest context window, like Gemini 2.5 Pro's **1 million tokens**, can hold only **about 50 files** of typical business documents all at once. We need the AI model to understand all 500 GB, but it can only see a tiny fraction at a given moment. This is where **embedding** comes in, and it's absolutely crucial to understand.

## Embeddings `[topic: embeddings / semantic similarity]` `[example: vacation vs holiday]` `[example: jeans dress-code]`
Embeddings transform how we think about information. Instead of storing text as words, we convert meaning into numbers. The sentences "employee vacation policy" and "staff time off guidelines" use completely different words but mean essentially the same thing — embeddings capture that **semantic similarity**.

How it works: an embedding model takes text and converts it into a **vector, typically 1,536 numbers** that represent the meaning. Similar concepts end up with similar number patterns — e.g., "vacation" and "holiday" will have vectors that are mathematically close to each other.

For Tech Corp, this means we can find relevant documents based on what someone *means*, not just the exact word used. When an employee asks, "Can I wear jeans [correction: transcribed "genes"] to work?", the system will find the dress-code policy even if it never mentions the word "jeans" specifically.

## LangChain — the abstraction layer `[topic: LangChain, LLM vs agent]` `[entity: LangChain, OpenAI, Anthropic, Google]`
Tech Corp needs a chatbot where customers can ask questions about company policy, product information, and support issues. The chatbot needs to remember conversation history, access the company knowledge base, and handle complex multi-step interactions.

Your first instinct might be to use OpenAI's SDK to build a quick chat interface, but you quickly realize massive missing pieces: storing chat messages, maintaining conversation context, connecting to Tech Corp's internal knowledge base, and handling the possibility that the company might switch from OpenAI to Anthropic or Google in the future. What seemed like a simple project becomes a massive undertaking. While you could write your own implementation to connect them, there's already a well-established abstraction layer called **LangChain**. LangChain is an abstraction layer that helps you build AI agents with minimal code, addressing all those pain points using pre-built components and standardized interfaces.

### LLM vs agent (the crucial difference) `[topic: agent autonomy]` `[example: damaged-product refund]`
- When you use LLMs like GPT, Claude, and Gemini **directly**, you're using them as a **static brain** that answers questions based on their training data.
- An **agent**, on the other hand, has **autonomy, memory, and tools** to perform whatever task it thinks is necessary to complete your request.

Example: a customer asks, "What's your company's policy on refunding my product that arrived damaged?" An agent will **self-determine** how to answer that request autonomously, instead of traditional software that requires conditional statements determining how a program should execute.

### LangChain components `[topic: LangChain pre-built components]` `[script: LangChain provider swap]`
LangChain comes with extensive pre-built components that handle the heavy lifting:
- **chat models** — provide direct access to LLM providers. Instead of writing custom API integration code, you set up OpenAI with `model = GPT-3 turbo` [as spoken; likely `gpt-3.5-turbo`] [flag: attribution inferred]. If requirements change to Anthropic, you change one line:
  > `LLM = chat anthropic(model = Claude 3 Sonnet)` [correction: transcribed "chat anthropic ... cloud3 sonnet"]
- **Memory management** — uses **MemorySaver** to automatically store and retrieve chat history; no need to build your own database schema or session management.
- **Vector database integration** — works through standardized interfaces. Whether you choose **Pinecone** or **ChromaDB**, LangChain provides consistent APIs (vector databases covered in the next couple chapters).
- **Text embedding** — uses **OpenAI embeddings** or similar components to convert Tech Corp's documents into vector representations; the embedding process becomes a single function call instead of managing API connections and data transformations manually.
- **Tool integration** — lets the agent access external systems; e.g., to query Tech Corp's customer database, create a tool the agent can call when it determines customer-specific information is needed.

Without LangChain, you'd need to build all this infrastructure yourself: API management for multiple LLM providers, vector database SDKs, embedding pipelines, semantic search logic, state management, memory system, and tool routing. The complexity grows exponentially.

LangChain's component library includes modules like: chat_anthropic API connections, ChromaDB vector database operations, OpenAI embeddings for text-to-vector conversion, MemorySaver for chat-history management, and custom tool definitions for external-system integrations. The agent orchestrates these components based on conversation context. Depending on the question asked, the agent uses the given tools (like vector databases) plus the context and the system prompt written in the API layer to autonomously handle your request. You can extend the agent's abilities with other pre-built tools LangChain offers, like custom database access, web search, and local file-system access.

## Lab: First AI API calls (OpenAI) `[topic: OpenAI API basics]` `[entity: OpenAI, Python]` `[example: OpenAI API lab]`
Mission: take you from absolute zero to being able to connect, call, and understand responses from OpenAI's APIs in a few progressive steps.

- **Environment verification:** activate the virtual environment, check Python is installed, ensure the OpenAI library is available, and confirm API keys are set. Without this foundation, nothing else works.
- **Understand OpenAI:** introduced to the company behind ChatGPT and their family of AI models, including **GPT-4, GPT-4.1 mini [correction: transcribed "GBT 4.1 mini"], and GPT-3.5 [correction: transcribed "GBT 3.5"]**. We'll work with the Python OpenAI library, which acts as a bridge between our code and OpenAI's server.
- **Task 1 — imports:** open a Python script and complete missing imports — specifically import the **OpenAI library and the OS library** — then run to confirm libraries are installed.
- **Authentication & client setup:** importance of an API client, an API key, and the base URL. The **API key works like a password** that identifies us and grants access; the **base URL** defines the server location where requests are sent.
- **Task 2 — initialize client:** plug in the correct environment variables — pass the **OpenAI API key** and **OpenAI API base** — then run to verify the client initialized and confirm connection to OpenAI's servers.
- **Chat completions:** OpenAI's conversational API where we send and receive messages like a chat. Three roles in a conversation: **system, user, and assistant**.
- **Task 3 — first live call:** uncomment lines defining the **model, role, and content**, configure so the AI introduces itself; run and the AI responds with an introduction.
- **Response object:** drill down the response path `response.choices.message.content` to extract the actual returned text. The response object contains other fields like usage statistics and timestamps, but most of the time what we need is the **content** field.
- **Task 4 — extract response:** update the script to extract the AI's response using the exact path; running confirms we can capture and display the returned text.
- **Tokens and costs:** every request consumes tokens. **Prompt tokens** are what we send in, **completion tokens** are what the AI sends back, and **total tokens** are the sum. **Output tokens are more expensive than input tokens**, so being concise can save money.
- **Task 5 — token usage:** extract **prompt, completion, and total tokens** from the response. The script is already set up to calculate costs, so once extracted and run, you see exactly how much the API call cost.
- **Key takeaway:** remember how to navigate the response object with `response.message.content`. Finer points (exploring usage fields, playing with different models) are left for you to explore.

## Lab: LangChain `[topic: LangChain multi-provider abstraction]` `[entity: LangChain, OpenAI, Gemini, xAI Grok]` `[example: LangChain lab]`
Key idea: instead of being locked into one provider's SDK and rewriting code whenever you switch, LangChain offers one interface that works everywhere. You can move from OpenAI to Google's Gemini or xAI's Grok by changing just a single word.

- **Environment verification:** run a script that checks whether LangChain and its dependencies are installed, validates API keys and base URL, and confirms access to different model providers.
- **Task 1 — SDK vs LangChain:** with the traditional OpenAI SDK you write **10 or more lines of boilerplate** just to make an API call, and switching providers means rewriting all of it. With LangChain the same logic is cut to **just three lines**, and switching providers is as simple as changing the model name. Complete both versions and run side by side — this is where we see the **70% reduction in code**.
- **Task 2 — multi-model support:** configure three providers — **OpenAI's GPT-4, Google's Gemini, and xAI's Grok** — all with the same class and structure. Run the exact same prompt through all of them and compare responses. Powerful for **A/B testing or balancing cost**, since you can evaluate multiple models instantly without changing code structure.
- **Task 3 — prompt templates:** instead of hard-coding separate prompts for every variation, create one reusable template with placeholders, then fill variables dynamically, just like **f-strings in Python**. Eliminates maintaining hundreds of slightly different prompt files. Test it with multiple inputs.
- **Task 4 — output parsers:** AI responses are often free text, but code needs structured objects. Add parsers that transform responses into **lists or JSON objects**, so you access clean Python lists or dictionaries directly.
- **Task 5 — chain composition:** LangChain lets you connect components with the **pipe operator, just like Unix pipes**. Instead of writing multiple variables for each step (create a prompt, send it to the model, get a response, parse the result), chain everything together: with one line link prompts, models, and parsers, then invoke the chain to get structured output.
- **Recap:** LangChain reduces boilerplate, enables multi-model flexibility, creates reusable templates, parses structured outputs, and ties everything together with elegant chaining.

## Prompt engineering `[topic: prompt engineering techniques]` `[example: "what is the policy?" vs specific]` `[example: role definition]`
This is a technique about *how you send your prompt* to the agent you built. The quality of your prompt directly impacts the quality of responses.

- **Specificity example:** prompting "What is the policy?" pulls a lot of irrelevant details. A more specific prompt — "What's the company's remote work policy for international employees?" — leads to a more accurate result.
- **Role definition example `[script: agent role prompt]`:** you might write a detailed prompt like:
  > "You are a Tech Corp customer support expert. When you're asked about the company's policy, you are to always respond with bullet points for easier readability."

Controlling the agent's behavior directly benefits from a well-written prompt. Different prompt techniques — **zero-shot, one-shot, few-shot, and chain-of-thought** — each have their own use case:

- **Zero-shot:** asking AI to perform a task **without providing any examples**. E.g., "Write a data privacy policy for our European customers." You rely entirely on the AI's existing knowledge base, since no examples are given.
- **One-shot / few-shot:** similar to zero-shot, but you **provide examples** of how the agent should respond directly within the prompt. E.g., "Here's how we format our policy documents. Now write a data privacy policy following the same structure." Because you provided a template, the AI follows your formatting and style more consistently.
- **Few-shot learning (LLM side):** the act of learning from the LLM side, where even though the LLM might not have seen the exact training data for your unique request, it can demonstrate the ability to fulfill it from similar examples provided.
- **Chain-of-thought:** you provide the model with a trail of steps to think through how to solve a problem. Instead of "Fix our data retention policy," you use chain-of-thought `[script: chain-of-thought data-retention steps]`:
  > "Here's how you fix data retention policy. Review current GDPR requirements for data retention periods, then analyze our existing policy for specific gaps, then research industry best practices for similar companies, and finally draft specific recommendations with implementation steps. Now, fix our customer policy."

  Providing how the LLM should break down the request gives an exact blueprint. Here we're not explicitly telling the agent how to fix the customer policy — we give the reasoning steps for the model to fix accordingly.

## Lab: Prompt engineering `[topic: prompt technique comparison]` `[entity: LangChain, GDPR]` `[example: prompt-engineering lab]`
Problem addressed: AI can give vague or inconsistent responses or not follow instructions. Solution: structured prompting techniques (zero-shot, one-shot, few-shot, chain-of-thought), each controlling AI behavior differently.

- **Environment verification:** the provider script checks LangChain and its OpenAI integrations are installed, confirms API key and base URL are set, and ensures prompt-template utilities are available.
- **Task 1 — zero-shot:** compare a vague instruction vs a very specific prompt. Simply asking the AI to "write a policy" results in a long generic essay. But specifying **"write a 200-word GDPR-compliant privacy policy for a European customer with 30-day retention period"** yields a focused, useful, constraint-aligned response. Shows why being specific is crucial in zero-shot.
- **Task 2 — one-shot:** provide **one example** for the AI to follow, like a single template. Give the AI **one refund policy example with five structured sections**, then ask it to produce a remote-work policy replicating the same style and structure.
- **Task 3 — few-shot:** provide **multiple examples** so the AI learns format, tone, patterns, and style. E.g., giving **three examples of empathic support replies** [correction: transcribed "emphatic"] teaches the model to handle customer-support issues consistently.
- **Task 4 — chain-of-thought:** encourages the AI to show its reasoning step by step, breaking a problem into steps and working through it systematically for clearer, more reliable, more accurate outputs on complex reasoning tasks.
- **Task 5 — head-to-head comparison:** run the same problem through zero-shot, one-shot, few-shot [correction: transcribed "view shot"], and chain-of-thought. Each has strengths: **zero-shot is quick; one-shot ensures formatting; few-shot enforces tone and consistency; chain-of-thought excels at detailed reasoning.**
- **Key takeaway:** the right technique can make your prompts **10 times more effective**. You now have the foundation to decide whether you need speed, structure, style, or reasoning.

Next lab: vector databases and semantic search.

## Mid-course recap `[topic: recap]`
- Learned what an LLM is and how LLMs use what's inside the context window.
- To solve Tech Corp's requirement of searching 500 GB of data, determined **embedding** is a good way to search a massive set of documents.
- Went over LangChain and its functions — it lets us easily build agentic applications like Tech Corp's chatbot.
- Now that we have the LangChain application, we need to search through these large document sets.

## Vector databases `[topic: vector databases]` `[example: employee handbook / vacation vs time off]` `[script: SQL LIKE query]`
Say inside the 500 GB, your company has an "employee handbook" covering policies like time off, dress code, and equipment use. Employees might ask "vacation policy" but miss "time off guidelines." Building a database around this is tricky.

**Conventional (SQL) approach `[script: SQL similarity search]`:** in a structured database like SQL you typically do similarity search:
> `SELECT * FROM documents WHERE content LIKE '%vacation%'` (or 'vacation policy' with a wildcard before and after)

To expand the result set you might broaden scope by adding `VAC` or `VAC POL`. The drawback: it **puts the onus on the person searching** to get the search term formatted correctly.

**The alternative:** what if, instead of storing data by value, we store the *meaning* of those words? Then when you search by sending the question itself — "Can I request time off on a holiday?" — the database returns only relevant data based on the meaning. This is the spirit of what vector databases address: **storing data by the embedding** — searching by meaning instead of by value. Popular implementations: **Pinecone and ChromaDB**, designed to handle embeddings at scale and provide efficient retrieval based on semantic similarity; also great for prototyping something quick.

**Where the burden shifts:** with a SQL database, the burden is on the user searching (to structure the query). With vector databases, the burden is on **you setting up the database**, since you're making it easier for whoever searches. This is why the method is extremely popular paired with LLMs: you don't have to train separately on how the LLM should search your database — the LLM can freely search by meaning with confidence the database returns relevant data.

### Key concepts for setting up a vector database

**Embedding `[topic: embedding value→meaning]`:** the key concept that takes the medium from value to meaning. In SQL you store handbook values straight-up; in a vector DB you convert the value into semantic meanings stored as embeddings. "Holiday" and "vacation" should semantically share a similar space. Before the sentence *"employee shall not request time off on holidays"* is added to the database, the system runs it through an **embedding model**, which converts that sentence into a long vector of numbers. When you search, you're comparing this exact vector — so when someone asks "Can I take vacation during a holiday?" the database can still service the request even though phrasing differs. The fundamental shift: searching by meaning, not exact wording.

**Dimensionality `[topic: embedding dimensionality]`:** a word doesn't just have one meaning to learn from. "Vacation" can have different semantics depending on context, and capturing intricacies like tone, formality, and other features gives richness. **Typically we use 1,536 dimensions today** — a good mix of not too much burden in size while giving enough context for depth in each search.

**Retrieval side — scoring and chunk overlap `[topic: retrieval tuning]`:** once the embedding is stored with proper dimension, two major angles remain on the retrieval side. Since we aren't doing SQL `WHERE` searches, we must decide what counts as a match and by how much — done via **scoring** and **chunk overlap**. Serious trade-off: a properly set-up vector database makes searching much more flexible, but getting it properly configured often adds complexity up front.
- **Scoring** `[example: Florida vs vacation]`: a threshold you set for how similar results must be to count as a proper match. E.g., "Florida" has some similarity to "vacation" (people go there for vacation), but "Can I take my company laptop to Florida?" is very different from "Does my company allow vacation to Florida?" — one asks about IT-jurisdiction policy, the other about vacation policy. Setting a score threshold based on the question helps limit low-similarity results from counting as matches.
- **Chunk overlap** `[topic: chunking]`: in SQL we store things row by row, but in vector databases values are often **chunked** going in. When you chunk down an entire employee handbook, the meaning can get chunked with it — so we allow **chunk overlap** to let context spill over, leaving enough margin for the search to work properly.

## Lab: Semantic search engine (TechDocs Inc.) `[topic: semantic search build]` `[entity: TechDocs Inc., ChromaDB, Sentence Transformers, all-MiniLM-L6-v2, NumPy]` `[example: reset password / password recovery]`
Story: **TechDocs Inc.**, where users search documentation **10,000 times a day**, but **more than half** of those searches fail. Why? Traditional keyword search can't connect "reset password" with "password recovery process." Mission: build a search system that understands meaning, not just words.

- **Environment setup:** install libraries that make vector search possible — **Sentence Transformers** (embeddings), **LangChain** (orchestration), **ChromaDB** (vector database), and utility libraries like **NumPy**. Verify with a provided script.
- **Understand embeddings:** the backbone of semantic search — convert text into numerical vectors; similar meanings end up close in mathematical space. "Forgot my password" and "account recovery" look very different in words but almost identical in vector form.
- **Task 1 — embeddings in action:** initialize the **mini-LM model**, encode both queries and documents, and calculate similarity using **cosine similarity**. Running it shows a search for "forgot password" successfully matches "password recovery."
- **Document chunking:** large documents can't be embedded all at once, so split them into small chunks. Cutting too bluntly loses context — that's why **overlapping chunks** matter (they preserve meaning across boundaries). Example: setting a **chunk size of 500 characters with 100 characters overlap** can improve retrieval accuracy by **almost 40%**.
- **Task 2 — chunking:** edit a script to import LangChain's **RecursiveCharacterTextSplitter** and set chunking parameters; running confirms documents are split into overlapping pieces.
- **Vector stores:** embeddings alone are just numbers — you need a system to store and search them efficiently. That's **ChromaDB**: a production-ready vector database that can handle **millions of embeddings**, perform similarity search in **milliseconds**, and support metadata filtering.
- **Task 3 — vector store:** create a vector store using ChromaDB — import necessary classes, configure the embedding model, run the script; you now have a working vector store that accepts documents and retrieves them semantically.
- **Task 4 — semantic search:** implement the full pipeline — convert the user query into an embedding, search the ChromaDB store, retrieve the most relevant document chunks, return them. E.g., "work from home policy" now correctly surfaces "remote work guidelines." Configure the query, **set the number of top results** to return, and establish a **threshold for similarity scores**.
- **Recap:** started with a broken keyword search where **60% of searches failed**; learned embeddings, smart document chunking, vector stores, and semantic search. By the end, built a production-ready search engine with a **95% success rate**. Deeper experiments (adjusting chunk sizes, testing different embedding models, adding metadata filters) left to explore.

## RAG (Retrieval-Augmented Generation) `[topic: RAG pipeline]` `[example: remote work policy for international employees]`
Instead of searching through the entire 500 GB, the AI assistant can fit relevant pieces into its context window and generate output. This is **RAG — retrieval-augmented generation**. Example question: "What's our remote work policy for international employees?" Break RAG into three steps:

- **Retrieval:** just as we convert documents into vector embeddings to store them, we do the exact same step for the question ("What's our remote work policy for international employees?"). Once the word embedding for the question is generated, it's compared against the embeddings of the documents. This is **semantic search** — instead of static keywords, the meaning and context of the query is used to match against the existing dataset.
- **Augmentation:** the process where the retrieved data is **injected into the prompt at runtime**. Why special? Typically AI assistants rely on what they learned during pre-training — static knowledge that can become outdated. Instead, the goal is to have the assistant rely on up-to-date information stored in the vector database. The semantic search result is added to the prompt, serving as **augmented knowledge** — real, up-to-date, private data. All this occurs **without needing to fine-tune or modify the LLM** with custom data.
- **Generation:** the assistant generates the response given the semantically relevant data retrieved from the vector database. For the prompt "What's our remote work policy for international employees?", it demonstrates understanding of your company's knowledge base using documents related to remote work and policy. Since the prompt specifies "international employees," the generation step uses its own reasoning to wrestle with the provided data to best answer.

RAG is powerful — it can instantly improve depth of knowledge beyond training data — but calibration is an acquired skill. Setup differs system to system because it heavily depends on the dataset. Example: **legal documents require different chunking strategies than a customer support transcript** — legal documents often have long structured paragraphs that must be preserved intact, while conversational transcripts can be fine with **sentence-level chunking with high overlap** to preserve context.

## Lab: RAG pipeline `[topic: RAG build]` `[entity: ChromaDB, Sentence Transformers, OpenAI, Hugging Face, GPT-4.1 mini]` `[example: "yes, you can work three days from home"]`
Taking semantic search to the next level by adding AI-powered generation. Until now we found relevant documents with high accuracy (matching "remote work policy" when someone searches "work from home"), but the CEO wants more: instead of retrieving a document, the system should answer directly — something like **"Yes, you can work three days from home,"** not just showing a PDF.

- **Environment setup:** activate the Python environment and install key libraries — **ChromaDB** (vector storage), **Sentence Transformers** (embeddings), and **LangChain** with integrations for **OpenAI and Hugging Face**. Verify with the provider script.
- **Task 1 — vector store:** initialize a ChromaDB client, create/get a collection named **`TechCorp_RAG`**, and configure the embedding model **all-MiniLM-L6-v2** [correction: transcribed "all mini LML6v2"]. This is the system's memory — where all company documents are stored as vectors for semantic search.
- **Task 2 — document processing & chunking:** unlike the earlier lab's fixed-size character chunks, here we upgrade to **paragraph-based chunking with smart overlaps**. The goal is to preserve meaning so each chunk contains complete thoughts — crucial for RAG because answer quality depends on coherent chunks of context.
- **Task 3 — LLM integration:** connect OpenAI model **GPT-4.1 mini**. The API key and base are pre-configured. Set generation parameters like **temperature, max tokens, and top-p** [correction: transcribed "top pay"] values. Test simple text generation before layering retrieval and augmentation.
- **Task 4 — prompt engineering for RAG `[script: RAG anti-hallucination system prompt]`:** build a structured prompt template that always ensures context is included. The system prompt makes clear that answers must come **only from the retrieved documents**. If the information isn't in context, the AI must respond with:
  > "I don't have that information in the provided documents."

  This keeps answers factual and prevents hallucinations.
- **Task 5 — complete RAG pipeline:** wire everything together — embed the user query, search ChromaDB, **retrieve the top three chunks**, build a context-aware prompt, and generate an answer using the LLM. Final touch: **source attribution** — every answer points back to the document it was derived from. This transforms the system into a full production-ready QA engine.
- **Recap:** simple document search evolved into a system that retrieves, augments, and generates answers — the same architecture that powers tools like **ChatGPT, Claude, and Gemini**. Deeper parts (experimenting with chunk strategies, refining prompts) left to explore.

## LangGraph `[topic: LangGraph stateful workflows]` `[entity: LangGraph, LangChain, GDPR]` `[example: EU data-privacy compliance workflow]`
We covered a simple chat application that lets us chat with documents using vector databases and RAG. Most real-world business cases are slightly more complicated. In Tech Corp's case, requirements might extend to connecting the agent to a **human resource management system** to pull employee documents, cross-reference, and make personalized responses.

LangChain has limitations: when requirements become more complex (multi-step workflows, conditional branching, iterative processes), you need something more sophisticated for orchestration. That's where **LangGraph** becomes essential. LangGraph extends LangChain to handle complex multi-step workflows beyond simple Q&A.

Example: a customer asks, "I need to understand our data privacy policy for EU customers." Assuming the 500 GB database contains EU-specific regulations, we create a system to analyze Tech Corp's data privacy policies for EU customers, ensuring compliance with GDPR, local regulations, and company standards. In traditional development you'd write code that sequentially and conditionally calls different sections. With LangGraph, this becomes a **graph** where each node handles a specific responsibility:
- **Node 1:** search and gather privacy policy documents
- **Node 2:** extract and clean document content
- **Node 3:** evaluate GDPR compliance using LLM analysis
- **Node 4:** cross-reference local EU regulations
- **Node 5:** identify compliance gaps and generate recommendation

**Node** — an individual unit of computation; think of a function you can call.

**Edges `[topic: edges / execution flow]`:** once all nodes are created, you connect them; this connection is an **edge**. Edges define execution flow. After node 1 gathers documents, the edge routes to node 2 for content extraction. After node 3 evaluates compliance, a **conditional edge** either routes to node 4 for additional analysis or jumps to node 5 for report generation.

**Shared state / StateGraph `[topic: shared state]` `[script: ComplianceState TypedDict]`:** beyond nodes and edges, there's shared state between each node, made possible using a **StateGraph** that stores information throughout the entire workflow. For example:
> `class ComplianceState (TypedDict):`
> `  topic: string`
> `  documents: list of string`
> `  current documents: optional string`
> `  compliance score: optional integer`
> `  gaps: list of string`
> `  recommendation: list of string`

As the workflow progresses, each node updates relevant state variables:
- Node 1 populates `documents` with found policy files
- Node 2 processes individual documents and updates `current documents`
- Node 3 calculates `compliance score`
- Node 4 identifies `gaps`
- Node 5 generates `recommendation`

The StateGraph orchestrates execution based on configured flow. **If node 3 determines compliance score is below 75%**, the conditional edge routes back to node 1 to gather additional documents. **If the score exceeds 75%**, execution proceeds to node 5 for final report generation.

This creates powerful capabilities: **loops for iterative analysis, conditional branching on intermediate results, and persistent state** that maintains context across the entire workflow. For Tech Corp's compliance assistant, LangGraph is an essential tool for workflow automation.

## Lab: LangGraph research assistant `[topic: LangGraph build]` `[entity: LangGraph, LangChain, OpenAI, DuckDuckGo, StateGraph]` `[example: research assistant with tools]`
LangGraph is a framework for building stateful, multi-step AI workflows. Unlike simple chains, it gives specific control over how data moves — branching logic, loops, and decision points. Goal: build a complete research assistant that uses multiple tools intelligently.

- **Environment setup:** activate the Python virtual environment and install required libraries — **LangGraph** itself, **LangChain**, and **OpenAI** integration. Run a verification script.
- **Task 1 — essential imports:** bring in **StateGraph, END, and TypedDict** to define the data flowing through the workflow; add a simple state field for **messages**. StateGraph holds the workflow and marks completion; the state holds shared data.
- **Task 2 — first nodes:** nodes are Python functions that take state as input and return partial updates. Define a **greeting node** and an **enhancement node**. One node outputs a basic greeting; the next improves it with a bit of flair — demonstrating how state accumulates step by step.
- **Task 3 — edges:** use **add_nodes** and **add_edges** to wire the greeting node to the enhancement node, building the first mini-workflow. Data flows from one function to another, state updating along the way.
- **Task 4 — multi-step flow:** add new nodes like a **draft step** and a **review step**, connect them, and see data move through multiple stages. Each step preserves state, adds detail, and passes it on — mimicking real-world pipelines where content is outlined, drafted, and polished.
- **Task 5 — conditional routing:** the system decides dynamically. If the query is short, it routes one way; if detailed, another. The **router** inspects the state and returns the next node name, making workflows flexible and adaptive.
- **Task 6 — tool integration:** add a **calculator tool**. The router checks if the query is math-related; if so, it routes to the calculator node, which computes the answer. First glimpse of integrating specialized tools directly into workflows.
- **Task 7 — research agent:** combine the calculator with a **web search tool like DuckDuckGo**. Depending on the query, the system decides whether to perform a calculation, run a web search, or handle text normally — dynamic tool orchestration, the foundation of modern AI agents.
- **Recap:** went from simple imports to a fully functional research assistant — building nodes, connecting them, designing multi-step flows, adding routing logic, integrating tools. Deeper experiments (chaining more advanced tools, refining router logic) left to explore.

## MCP (Model Context Protocol) `[topic: MCP]` `[entity: MCP, Anthropic, FastMCP, GitHub, GitLab, SQL, MongoDB]` `[example: order status 1234]` `[script: FastMCP CustomerDB]`
One final piece, popular since Anthropic's release **back in November 2022** [as stated in source; MCP was publicly released November 2024] [flag: attribution inferred] — **MCP, or Model Context Protocol**.

Tech Corp's AI document assistant works well for the internal knowledge base, but employees may need to access external systems: customer database, support systems, inventory management software, and other third-party APIs. Writing custom integrations for all these API connections takes huge time.

MCP functions like an API but with crucial differences that make it perfect for AI agents. **Traditional APIs** expose endpoints that require you to understand implementation details, leading to rigid integrations tied to specific systems. **MCP** doesn't just expose tools — it provides **self-describing interfaces** that AI agents can understand and use autonomously. Key advantage: unlike traditional APIs, MCP puts the burden on the **AI agent** rather than the developer.

When you start an MCP server, an instance starts and establishes a connection with your AI agent. Example — **customer database MCP:** when someone asks "What's the status of order 1234?", the AI uses an MCP to query Tech Corp's order management system, retrieves the current status, and provides a complete response. The same logic applies to support tickets, inventory databases, and notification systems — plug into existing MCP server integrations to extend the agent's capabilities.

**Simple MCP server code `[script: FastMCP CustomerDB server]`:**
- `FastMCP("CustomerDB")` — starts the MCP server with the name **CustomerDB**.
- `@mcp.tool` — exposes a function to MCP clients that the AI can call like an API.
- Function parameters and return types — tell the MCP client what inputs are required and what type of output to expect.
- A `customers` variable — a fake database, in this case stored in memory; in your company's case you can connect it to a **SQL database, MongoDB, or any other custom database** holding customer information.

Looking at this code might confuse you about what MCP really is, since it's often talked about as simple plug-and-play — and you're right. The difference: this MCP server code only needs to be **written once, and it doesn't have to be you**. A community of MCP developers may have written custom MCP servers for popular tools like **GitHub, GitLab, or SQL databases**, and you can use them directly on your agent without writing the code yourself. That's where the power of MCP really comes from.

## Lab: MCP `[topic: MCP build]` `[entity: MCP, FastMCP, LangGraph, LangChain, OpenAI]` `[example: calculator + weather servers]`
Going deeper into MCP and learning to extend LangGraph with external tools. Think of MCP as a **universal port, like USB**, that lets AI systems connect to any tool, database, or API in a standardized way. LangGraph agents can then go beyond built-in logic and integrate external services seamlessly.

- **Environment setup:** activate the virtual environment and install key packages — **LangGraph** (workflow framework), **LangChain** (core abstractions), and **LangChain OpenAI** (model integration). The setup also prepares **FastMCP**, the framework used to build MCP servers. Verify with the provided script.
- **MCP architecture overview:** the MCP protocol acts as a bridge between an AI assistant built with LangGraph and external tools. Flow: the **MCP server exposes tools and schemas**, LangGraph integrates with them, and queries are routed intelligently. The naming convention **`MCP_server_tool`** ensures clarity when multiple tools are involved. **USB analogy:** the protocol is the (USB) support/standard, the server is a device, the tools are its functions, and LangGraph is the computer that uses them.
- **Task 1 — MCP basics:** create your first MCP server — initialize a server called **`calculator`**, define a function as a tool with the **`@mcp.tool`** decorator, and run it with the **stdio transport** [correction: transcribed "SCTIO transport"]. Shows how simple it is to expose a structured function as an external tool LangGraph can consume.
- **Task 2 — integrate MCP with LangGraph:** connect the calculator server to an agent — configure the client, fetch tools from the server, and **create a React agent** (`create_react_agent`) that decides when to call the calculator.
- **Task 3 — multiple MCP servers:** add another server — a **weather service**. LangGraph orchestrates between both: retrieves available tools, creates an agent with access to both servers, and routes queries intelligently. Math question → calculator responds; weather question → weather tool responds. The true power of MCP: multiple servers working together under a unified AI agent.
- **Recap / key takeaways:** MCP is **universal** — it can connect any tool to any AI; **routing** is what gives it power; the design is **extendable** so you can add servers anytime. Explorations (exposing databases, APIs, or file systems through MCP) left to explore.
- **Next:** experimenting with resource exposure, human-in-the-loop approval flows, and eventually deploying production-ready MCP packages.

## Putting it all together `[topic: complete system outcomes]` `[entity: Tech Corp]`
Having put together context windows, vector databases, LangChain, LangGraph, MCP, and prompt engineering, Tech Corp can now do complex document search that went from **manual searching taking up to 30 minutes to now less than 30 seconds** using the AI agent. There's higher accuracy from context-aware semantic search (RAG). The chat application UI gives users more satisfaction — it keeps track of conversation history and gives better overall intuition. Availability is **24/7** as long as the application is running.

And this is just the beginning: imagine layering on **predictive analytics, proactive compliance agents, and workflow automation** that doesn't just answer questions but actively solves problems before employees even ask. The shift from static documents to living, intelligent systems marks a turning point — not just for Tech Corp, but for how every business can unlock the full value of its knowledge using agents.

---

## Examples & case studies
- **Pi-digit memorization** — reciting `3.14159 2653589791` from memory — illustrates the LLM context-window limitation (holding many tokens at once is hard).
- **Apple-farm word problem** — Sally 14 apples, "apples are often red," "12 is a nice number," Bob 0 red + 2 green apples, "green apples often taste bad" → answer **16** — illustrates irrelevant context in the window.
- **"Can I wear jeans to work?"** — embeddings surface the dress-code policy even without the word "jeans" — illustrates semantic similarity.
- **Damaged-product refund question** — an agent self-determines how to answer — illustrates agent autonomy vs conditional software.
- **"What is the policy?" vs specific remote-work prompt** — specificity improves answer quality — prompt engineering.
- **Chain-of-thought data-retention fix** — 4-step blueprint (review GDPR periods → analyze gaps → research best practices → draft recommendations) applied to fix a different (customer) policy.
- **Employee handbook / "vacation" vs "time off guidelines"** — motivates vector DB over SQL LIKE queries.
- **Florida vs vacation scoring** — "laptop to Florida" (IT jurisdiction) vs "vacation to Florida" (vacation policy) — illustrates similarity-score thresholds.
- **TechDocs Inc.** — 10,000 searches/day, >50% (60%) fail with keyword search; "reset password" ↔ "password recovery"; built to **95% success rate**; chunk 500 chars / 100 overlap → ~40% better retrieval accuracy.
- **RAG "work three days from home"** — answering directly instead of showing a PDF; guard prompt "I don't have that information in the provided documents"; top-3 chunks + source attribution.
- **Legal docs vs support transcripts** — different chunking strategies (structured paragraphs preserved intact vs sentence-level chunking with high overlap).
- **EU data-privacy GDPR compliance** — 5-node LangGraph workflow with 75% compliance-score conditional loop.
- **LangGraph research assistant** — calculator + DuckDuckGo web search, router-driven tool orchestration.
- **Order status 1234** — customer-database MCP retrieves current order status.
- **Calculator + weather MCP servers** — LangGraph routes math vs weather queries to the right server.
- **Tech Corp end state** — 30 min → <30 sec search, 24/7 availability, RAG-based accuracy, conversation history UI.

## Named entities
- **ChatGPT** — OpenAI product; released late 2022; example of a RAG-powered tool.
- **OpenAI** — LLM provider; GPT family; SDK; embeddings; API used across labs. Models named: GPT-4, GPT-4.1, GPT-4.1 mini, GPT-3.5, "GPT-3 turbo," GPT (general).
- **Anthropic** — LLM provider; Claude; associated with MCP release; Claude Opus 4 (200,000-token context); "Claude 3 Sonnet" in code example.
- **Google** — LLM provider; Gemini; Gemini 2.5 Pro (1M-token context).
- **xAI** — LLM provider; Grok 4 (256,000-token context) [transcribed "XAI Groc"].
- **Transformer models** — the architecture underlying GPT, Claude, Gemini.
- **LangChain** — abstraction layer for building AI agents with minimal code; standardized provider/vector-DB/embedding/memory/tool interfaces.
- **LangGraph** — extends LangChain for stateful, multi-step workflows (nodes, edges, StateGraph).
- **MCP / Model Context Protocol** — self-describing tool interface standard for AI agents; "USB for AI."
- **RAG** — retrieval-augmented generation pipeline.
- **Vector database** — stores data by embedding for meaning-based search.
- **Pinecone** — vector database implementation.
- **ChromaDB** — production-ready vector database (millions of embeddings, millisecond search, metadata filtering).
- **Sentence Transformers** — embedding library used in labs.
- **all-MiniLM-L6-v2 / "mini-LM"** — embedding model used in semantic-search and RAG labs.
- **NumPy** — utility library in semantic-search lab.
- **DuckDuckGo** — web-search tool integrated in the LangGraph research assistant.
- **Hugging Face** — integration alongside OpenAI in the RAG lab.
- **FastMCP** — framework for building MCP servers.
- **MemorySaver** — LangChain component for chat-history management.
- **RecursiveCharacterTextSplitter** — LangChain chunking utility.
- **create_react_agent ("React agent")** — LangGraph/LangChain agent that decides when to call tools.
- **StateGraph** — LangGraph construct holding the workflow and shared state.
- **GDPR** — EU data-protection regulation referenced in prompt and compliance examples.
- **SQL** — conventional structured database (LIKE-query comparison; possible MCP backend).
- **MongoDB** — possible MCP customer-database backend.
- **GitHub / GitLab** — tools for which community MCP servers may already exist.
- **Python** — language used in all labs; f-strings referenced.
- **Tech Corp / TechCorp** — the running fictional company (500 GB of internal documents; chatbot / compliance use cases).
- **TechDocs Inc.** — fictional company in the semantic-search lab (10,000 searches/day).

---

### Compaction notes
- **MCP release date:** the narrator says MCP has been "popular since Anthropic's release back in **November 2022**." This conflicts with the ChatGPT "late 2022" timeline and with the real-world MCP launch (November 2024). Preserved verbatim as "November 2022" with `[flag: attribution inferred]` at the assertion; not silently corrected.
- **Transcription corrections applied inline (recoverable misspoken words):** "Cloud"→Claude, "Groc/XAS Groc"→Grok/xAI, "GBT"→GPT, "cloud3 sonnet"→Claude 3 Sonnet, "genes"→jeans, "emphatic"→empathic, "view shot/V shot"→few-shot, "top pay"→top-p, "all mini LML6v2"→all-MiniLM-L6-v2, "SCTIO transport"→stdio transport, "NCP servers"→MCP servers, "depot explorations"→deeper explorations, "Langschain/Lane chain"→LangChain, "Lane Graph/Langraph/Lanegraph"→LangGraph, "gentic"→agentic, "GBT 4.1 mini"→GPT-4.1 mini. Each marked with `[correction:]` at its first/relevant occurrence.
- **`GPT-3 turbo`** in the LangChain provider-swap example is preserved as spoken; it is almost certainly `gpt-3.5-turbo` — flagged `[flag: attribution inferred]` rather than silently changed.
