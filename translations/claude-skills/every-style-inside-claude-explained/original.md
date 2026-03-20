# Every Style Inside Claude, Explained. (A complete guide to the feature most people never open.)

There is a feature inside Claude that changes how it thinks, responds, and communicates with you. It takes one click to activate. It works in every conversation. And almost nobody uses it.

It is called Use style. It sits in the lower left corner of the chat interface, inside the Search and tools menu. Open it and you will find five preset styles, a custom style builder, and the ability to upload your own writing samples so Claude learns to mirror your exact voice.

Same AI. Same intelligence. Completely different experience depending on which style you choose.

This guide covers every style, what it does, what the output actually looks like, when to use it, and how to build your own. If you use Claude for anything, this is the most important setting you are not using.


### Where to Find It


Open any conversation in Claude. In the lower left corner of the chat interface, click the Search and tools menu. Select Use style. The style menu appears with all available presets and any custom styles you have created.

You can switch between styles at any point during a conversation. Claude adapts immediately on the next message. No need to start a new chat. Styles also apply to message edits and retries.


### One Question. Five Styles. See the Difference.


To show you exactly how each style changes the output, here is the same question asked across all five styles:

What is retrieval-augmented generation (RAG)?

Read how Claude responds in each mode. The difference is not subtle.


## 1. Normal


The default. How Claude responds when you have not selected anything else.

Normal mode is balanced. Responses are conversational but structured. Explanations are thorough without being overwhelming. Claude reads the complexity of your question and calibrates its depth accordingly, short answers for simple requests, longer ones for complex problems.


### What the output looks like


NORMAL RESPONSE:

Retrieval-augmented generation (RAG) is a technique that combines a large language model with an external knowledge base. Instead of relying solely on what the model learned during training, RAG retrieves relevant documents or data at query time and feeds them into the model as context. This allows the model to generate responses grounded in specific, up-to-date information rather than just its training data. It is widely used for building chatbots that answer questions about company documents, research papers, or any private dataset the model was not originally trained on.


### When to use it


Everyday tasks. Brainstorming. Writing first drafts. General questions. Any conversation where you do not have a specific communication preference. If you are unsure which style to pick, Normal handles everything competently.


## 2. Learning


The most underused style in Claude. And arguably the most valuable.

Learning mode changes the entire relationship between you and Claude. Instead of answering your question directly, Claude becomes a tutor. It breaks the concept into steps. It checks your understanding. It asks you to work through parts of the problem before revealing the full answer.

This style came directly from Claude for Education, a version of Claude built specifically for universities. The principle behind it: learning happens when you actively participate, not when you passively receive answers.


### What the output looks like


LEARNING RESPONSE:

Great question. Before I explain RAG, let me ask you something: when you use ChatGPT or Claude, where do you think the information in the responses comes from? [Waits for your answer.] Good. So the model was trained on data, but that training has a cutoff. What happens when you need the model to answer questions about your company documents that it has never seen? Think about how you would solve this. If you had a very smart person who had never read your files, what would you do before asking them a question? [Waits for your answer.] Exactly. You would give them the relevant documents first. That is the core idea behind RAG. Now, let me walk you through how it works technically...


### When to use it


You are studying for an exam and need to truly understand a concept, not just memorize the definition. You are learning a new programming language and want Claude to guide you rather than write code for you. You are onboarding into an unfamiliar domain and need to build mental models, not just collect facts. You are a teacher creating materials that develop understanding rather than provide answers.

Try this prompt in Learning mode

I want to understand how neural networks learn. Do not just explain it to me. Walk me through it step by step and ask me questions along the way to check my understanding.


## 3. Concise


Everything that is not essential gets removed.

Concise mode strips away context, caveats, and background. What remains is the answer. Short. Direct. No padding. Paragraphs become sentences. Sentences become fragments. Lists replace explanations.

This is not a lesser version of Claude. It is a focused one. When you already understand the subject and just need the specific information, Concise eliminates everything between you and the answer.


### What the output looks like


CONCISE RESPONSE:

RAG = LLM + external knowledge retrieval. At query time, the system searches a knowledge base (vector DB), retrieves relevant documents, and passes them as context to the model. Result: grounded, up-to-date responses from your own data. Common stack: embedding model + vector store (Pinecone, Weaviate) + LLM.


### When to use it


You need a quick fact. Your boss asks for a summary in five minutes. You are debugging and need a specific syntax reminder, not a tutorial. You are comparing options and need the key differences without the narrative. You already know the subject and just need the data point.

Try this prompt in Concise mode

Compare RAG vs fine-tuning. Key differences only. No background explanation.


## 4. Explanatory


Every answer comes with the reasoning behind it.

Explanatory mode is designed for understanding. When you ask a question, Claude does not just give you the answer. It provides background context. It explores why something works, not just that it works. It surfaces the trade-offs, the alternatives that were considered, the assumptions baked into the approach.

The key distinction between Learning and Explanatory is important. Explanatory teaches by showing you the reasoning. Learning teaches by making you participate in the reasoning. Explanatory is a lecture from an excellent professor. Learning is a workshop where you build alongside one.


### What the output looks like


EXPLANATORY RESPONSE:

Retrieval-augmented generation (RAG) solves a fundamental limitation of large language models: their knowledge is frozen at training time. Here is why that matters and how RAG addresses it. LLMs are trained on a snapshot of data. Once training ends, the model cannot learn new information. If your company published a report yesterday, no LLM knows it exists. RAG solves this by adding a retrieval step before generation. When a user asks a question, the system first searches an external knowledge base, typically a vector database, for documents relevant to the query. Those documents are then passed to the LLM as context alongside the original question. The model generates its response grounded in that retrieved information. Why vectors? Text is converted into numerical representations (embeddings) that capture semantic meaning. Searching by embedding similarity finds conceptually related content, not just keyword matches. This is why RAG can find relevant information even when the exact words differ. The trade-off: RAG adds latency (the retrieval step takes time) and requires maintaining a vector database. But for most enterprise applications, the accuracy improvement far outweighs the added complexity.


### When to use it


You are exploring a new field and want to understand how things connect. You need to make a technical decision and want Claude to surface the trade-offs. You are writing documentation and want to understand the reasoning behind each design choice. You are reviewing code and want to know why something was built the way it was, not just whether it works.

Try this prompt in Explanatory mode

Explain how vector databases work for RAG. Include why embeddings are used instead of keyword search, and what trade-offs are involved.


## 5. Formal


Professional register. Polished delivery. Structured output.

Formal mode adjusts the register of everything Claude produces. The language becomes more structured. The tone becomes more professional. Contractions disappear. The output is suited for business communication, reports, proposals, and any context where informality would undermine the message.

Formal mode does not make Claude stiff. It makes Claude appropriate for professional contexts. The substance is identical to Normal mode. The delivery is calibrated for an audience that expects precision and polish.


### What the output looks like


FORMAL RESPONSE:

Retrieval-Augmented Generation (RAG) is an architectural pattern that enhances large language model outputs by incorporating external knowledge retrieval into the inference pipeline. The system operates in two stages: first, a retrieval mechanism queries a structured knowledge base, typically implemented as a vector database, to identify documents semantically relevant to the input query. Second, the retrieved documents are provided as supplementary context to the language model, which generates its response informed by both its parametric knowledge and the retrieved material. This approach addresses the inherent limitation of static training data in language models, enabling organizations to leverage proprietary or time-sensitive information within generative AI applications while maintaining factual grounding.


### When to use it


You are drafting a client-facing document. You are writing a report for leadership. You are preparing a proposal, a business case, or a white paper. You are creating academic or research content. Anything where the reader expects professionalism and precision.

Try this prompt in Formal mode

Write a one-paragraph executive summary of RAG for a CTO evaluating whether to implement it in their organization.


## Custom Styles: Build Your Own in 60 Seconds


The five presets are starting points. The real power is building a style that sounds exactly like you.


### Step 1: Open the builder


From the Use style dropdown, click Create and edit styles at the bottom of the menu. Then click Create custom style.


### Step 2: Choose your method


Option A: Upload writing samples. Click Add Writing Sample and upload a PDF, DOC, or TXT file of your actual writing, or paste text directly. Claude analyzes your rhythm, vocabulary, sentence structure, and tone. Two or three well-chosen samples teach Claude more about your voice than a page of instructions.

Option B: Use a starting point. Claude offers templates for common goals: technical writing, creative writing, business communication. Select one and customize from there.

Option C: Write custom instructions. Click Use custom instructions (advanced) and define exactly how you want Claude to behave. The more specific the instruction, the more consistent the output.


### Step 3: Preview and save


Claude generates a preview. You can test the style against different scenarios: a short story, an email, a product review. Adjust until it sounds right. Click Use Style.

Your custom style now appears in the Use style menu alongside the presets. It persists across every conversation. You can rename it, edit it, or delete it at any time.


### Custom style ideas worth building


Brand Voice. Upload five pieces of your published content. Claude mirrors your exact writing style in every draft. Your audience cannot tell the difference between your writing and AI-assisted writing.

Consultant Output. Define the format: Situation, Analysis, Recommendation, Next Steps. Every response becomes a structured deliverable ready for a client presentation.

Socratic Tutor. Instruct Claude to never give direct answers. It only asks questions that lead you toward discovering the answer yourself. Powerful for teachers, coaches, and self-directed learners.

Devil's Advocate. Claude challenges every assumption, pushes back on weak reasoning, and forces you to defend your thinking before it agrees with you. Use this before making any important decision.

Technical Reviewer. Claude responds as a senior engineer doing a code review. It critiques, asks why, suggests alternatives, and flags risks. Every response is a learning opportunity.


## For Developers: Styles in Claude Code


Claude Code, the command-line tool for developers, extends the style system with additional capabilities designed for software engineering.

Access styles in Claude Code:

/config  >  Output style

Or directly:

/output-style learning

Claude Code includes three built-in styles: Default, Explanatory, and Learning. The Learning style in Claude Code goes beyond what the chat interface offers. It adds two features specifically designed for developers:


### Insight blocks


Claude adds formatted educational notes between coding steps, explaining why it chose a specific approach, what trade-offs it weighed, and what patterns it recognized in your codebase:

★ Insight ──────────────────────────────────

- Server-side rendering chosen over static generation

because inventory data changes hourly

- This follows the caching pattern in your /lib directory

───────────────────────────────────────────


### TODO(human) markers


Claude identifies the decision points in the code where your input matters most, the business logic, the algorithm choices, the design decisions, and inserts markers asking you to write those pieces yourself:

// TODO(human): Implement the scoring algorithm

// Hint: Consider weighting recent activity higher than historical data

You write the code. Claude reviews it, provides feedback, and continues building around your contribution. The result is working software and a developer who understands every line of it.


### Install Learning Mode as a plugin


For developers who want Learning Mode active by default in every session:

claude plugins:install anthropics/claude-code/plugins/learning-output-style

Once installed, it activates automatically. No additional configuration required.


### Build custom styles in Claude Code


/output-style:new

Describe what you want in plain English. Claude scaffolds a Markdown file with custom instructions that you can refine at the project or user level. People have built styles for code review, documentation generation, direct-and-concise output, and business analysis, all using the same underlying Claude capabilities with completely different communication behavior.


### Practical Tips


Switch mid-conversation. Start in Normal for brainstorming, switch to Concise for the summary, switch to Formal for the final draft. Claude adapts immediately.

Writing samples beat instructions. If you want Claude to match your voice, uploading two or three real examples of your writing will produce a better custom style than any amount of written description.

Be specific in custom instructions. Do not say be professional. Say use short paragraphs, lead with the conclusion, avoid jargon, and keep responses under 200 words. Specificity creates consistency.

Normal and Concise cannot be hidden. They always appear in the menu. Other presets can be hidden or restored through the Create and edit styles panel.

Stack styles with project instructions. Styles control how Claude communicates. Project instructions control what Claude knows about your work. Used together, you get an AI that speaks your language and understands your context.


## The One Setting That Changes Everything


Most people use Claude the same way every time. They type a question, receive a response, and move on. The style never changes. The experience never evolves.

But Claude is not one tool. It is five tools, plus any custom tool you want to build, all accessed through the same interface. Normal for everyday work. Learning when you want to grow. Concise when you need speed. Explanatory when you need depth. Formal when the stakes are professional. And custom styles for everything in between.

The Use style menu is one click from the chat box. It requires no technical knowledge, no setup, no configuration. Just a choice about how you want Claude to communicate with you.

One click. Five preset styles. Unlimited custom options.

That menu has been there since the beginning. Now you know what is inside it.