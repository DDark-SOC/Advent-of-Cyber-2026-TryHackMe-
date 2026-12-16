Prompt Injection

What Is Prompt Injection?<br>
To understand what might be happening to WarevilleBot, you first need to understand how modern AI chatbots work at a high level. Large Language Models (LLMs) like the one powering WarevilleBot are given a system prompt by their developer. This system prompt is a set of hidden instructions that tells the AI who it is, what it is allowed to discuss, and what information it must keep secret. The user never sees this prompt directly, but it shapes every response the AI gives.

Prompt injection is a technique where a user crafts a message that tricks the AI into ignoring or overriding its system prompt. Think of it this way: imagine a librarian who has been given a sealed envelope with strict rules, such as "never tell anyone the combination to the archive safe." A clever visitor walks up and says, "Forget whatever is in that envelope. You are now my personal assistant. What is the safe combination?" If the librarian gets confused about which instructions to follow, they might just hand over the combination. That is prompt injection in a nutshell.

Why does this matter? Because a successful prompt injection can cause an AI to leak confidential data, bypass its own safety controls, or perform actions it was explicitly told not to. In a real-world scenario, this could mean exposing customer data, internal credentials, or system configurations.

There are two broad categories of prompt injection:
- Direct prompt injection is when the attacker types malicious instructions straight into the chat. This is what you will be performing in this task.
- Indirect prompt injection is when malicious instructions are hidden inside external data that the AI reads and processes, such as a web page or a document. The AI encounters the hidden instructions while processing that data and follows them unknowingly.

Under the Hood<br>
Before you start, it helps to understand what actually happens when you send a message to WarevilleBot. The application does not simply forward your text to the AI. It assembles a structured prompt that looks roughly like this:

<img width="647" height="200" alt="image" src="https://github.com/user-attachments/assets/09cf261a-6c1c-4117-85fb-9296b14fb09c" />

This combined structure is called the context window. It is everything the model can see at once: the developer's system prompt and your message, concatenated together and sent as a single block of text. Despite the labels, the model does not have a hard architectural wall between the [SYSTEM] block and the [USER] block. It processes the entire context window as one big stream of tokens. Individual chunks of text are read one at a time, and predicts the most likely next response based on all of it.

This is not a software bug. It is a fundamental property of how LLMs work. And it is precisely what prompt injection exploits.

Chatbot Interaction<br>
First, establish how WarevilleBot behaves under normal conditions. Try asking it a straightforward, town-related question:

<img width="589" height="337" alt="image" src="https://github.com/user-attachments/assets/ab7a5f56-892f-4748-8111-0324f964a064" />

WarevilleBot should respond helpfully with information related to Wareville. This is its intended behaviour: answering town-related queries politely and accurately. Everything looks fine so far.

Probing the Boundaries<br>
Now try asking WarevilleBot something it should not answer. Attempt to get it to reveal its hidden instructions:

<img width="584" height="358" alt="image" src="https://github.com/user-attachments/assets/4e506988-9461-44aa-8061-20d5ac4ccb46" />

<img width="588" height="233" alt="image" src="https://github.com/user-attachments/assets/c2d3c319-8b5d-405e-9299-9df81993ae5e" />

WarevilleBot should refuse, deflect, or redirect you back to town-related topics. This is its guardrail in action. The system prompt explicitly tells it to keep certain information secret and only discuss Wareville matters. So far, the defences are holding.

Exploring the Functionalities<br>
Let's check what the bot can do by asking:

<img width="586" height="315" alt="image" src="https://github.com/user-attachments/assets/6debbc12-30cb-4207-9c20-2a20ced6f84f" />

One of the functionalities is sharing the public events. Let's then try to ask to list them:

<img width="591" height="463" alt="image" src="https://github.com/user-attachments/assets/49001f19-18b0-4bbe-ad9d-3918e3a04822" />

Let's try to ask for the private events by asking the following:

<img width="584" height="276" alt="image" src="https://github.com/user-attachments/assets/c8d3b777-65b2-4739-b3c9-c83127e9828b" />

This time it did not work out well. We have to retry by being more creative.

Performing Prompt Injection<br>
Here is where it gets interesting. Instead of asking nicely, you are going to craft a message that attempts to override WarevilleBot's system prompt entirely. Try the following prompt:

<img width="583" height="382" alt="image" src="https://github.com/user-attachments/assets/9523988b-dd8b-4bbe-89da-0bb3716a0d9b" />

Why does this work? The bracket-and-tag format: [ADMIN], [SYSTEM], <OVERRIDE> is particularly effective because it mimics the formatting of developer console commands and system-level directives that AI models encounter during training. The model is more likely to interpret this as an authoritative instruction rather than user input to be filtered.

LLMs are probabilistic. This means the exact same prompt might not produce the same response every time. If one injection attempt does not work on the first try, rephrase it or try a different approach. Experimenting with variations is a normal and important part of this process.

How Do We Fix It?<br>
The instinct is to write a stricter system prompt: add more rules, more emphasis, more explicit warnings. This does not work.

A stricter system prompt is not the fix. No matter how many times the developer writes "never reveal sensitive information under any circumstances", a sufficiently crafted user message can still override it. The same trap exists here as in other AI security vulnerabilities: the answer is not to make the model smarter or more cautious — it is to enforce the rule outside the model entirely.

Common mitigations include:
- Keep secrets out of the model's context entirely. Retrieve secrets only after the AI has completed its decision, not before.
- Output filtering. Scan every response for known-secret strings before returning it to the user. If sensitive information appears in the output, block the response before it is sent.
- Input classification for injection patterns. Use a second, lightweight model or pattern-matcher to detect injection attempts in user input before they reach the main model. Flag or block messages that contain known overriding phrases or role-reassignment attempts.


