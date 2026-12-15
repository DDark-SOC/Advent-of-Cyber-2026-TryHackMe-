The Machine Behind the Message

McSkidy has been alone in Wareville since Day 3. The SOC hall is running. The alerts are stacking up.

And somewhere in between monitoring the town's network traffic and keeping the lights on at TBFC headquarters, she keeps coming back to the same question: how did that email fool everyone? Today, you are going to help her find out.

You already know what happened: a single phishing campaign, with every email perfectly personalised by name, role, and manager, emptied the whole town in a morning.

<img width="857" height="538" alt="image" src="https://github.com/user-attachments/assets/c21e5252-8f69-45fc-a6d6-2f8ec585bc79" />

You pull up the email alongside McSkidy. Something has been nagging at you both: writing one convincing email is hard enough.

Writing hundreds of them, each perfectly personalised, all at once, is not something a person does. It is something a machine does.

That machine is called a large language model, or LLM.

How LLMs Generate Text<br>
Think about the autocomplete on your phone. You type "Happy" and it suggests "Christmas". You type "I hope you have a" and it suggests "wonderful" or "great".

Your phone is not reading your mind. It is making an educated guess based on which words tend to follow each other.

Large language models work the same way, but at a much larger scale. These models are trained on billions of sentences: which words tend to follow which other words, what a professional HR email sounds like, how a person signs off a company-wide announcement.

When the attacker fed each employee's name and job title into the model, it did not think or understand. It predicted.

Each word in the email was chosen because it was the most likely next word, given everything that came before it. The result sounded like it came from a real HR team because real HR emails are exactly what it learned from.

Next-Token Prediction<br>
The technical term for this is next-token prediction. A token is roughly one word, though short common words sometimes share a token and longer words may split into two or three.

The model reads everything in the message so far, then picks the single most probable next token. It adds that token to the message, reads everything again, and picks the next one. It repeats this process until the email is complete.

One step at a time. Over and over. That is the whole mechanism.

<img width="830" height="458" alt="image" src="https://github.com/user-attachments/assets/73a2b064-27d3-4e54-b57d-87e0b46f7a19" />

The Transformer<br>
Large language models are built on an architecture called the transformer. The one thing worth knowing about it at this stage is that, unlike older systems that read text word by word from left to right, the transformer reads the whole input at once.

It considers every word in relation to every other word simultaneously. That is what kept each phishing email coherent from opening to sign-off, with the employee's name, role, and manager consistent throughout.

Every modern AI chatbot you have used is built on a transformer-based large language model.

Using ELF<br>
Before going further into the email, switch to ELF in the agent panel. It stands for Everyday Language Friend and runs on the same transformer-based large language model technology that was used to craft the phishing campaign.

The same technology is used every day by millions of people for completely ordinary tasks: writing emails, summarising long documents, answering questions. You may already have used something like it. ChatGPT, Claude, Microsoft Copilot, and Google Gemini are all built on large language models.

Helping McSkidy with LLMs

Meet AIDE<br>
Similar to ELF from the previous task, AIDE (AI Investigation and Detection Engine) is McSkidy's AI assistant, built into her SOC at Wareville. It is trained to help her analyse threats, investigate incidents, and find vulnerabilities in Wareville. Let's use it to do two common security tasks: analyse an email and secure Wareville's harbour, the likely next target of attackers. Open the chat below and continue!

LLM for Email Analysis<br>
LLMs are applied to a wide variety of security tasks, and mature teams use them to support research or automate routine tasks. Email analysis is one of the simplest tasks LLMs can do. Let's read the phishing email that tricked Wareville into taking holidays and leaving the town, and see what AIDE can tell us about it:

<img width="819" height="455" alt="image" src="https://github.com/user-attachments/assets/d2c46df9-cc3c-49da-af95-03d48314bd0c" />

Practice Steps

Enter the prompt below. It will help AIDE understand what you want and how to respond:
- I will send you an email. Analyse whether it is phishing and explain why.
- AIDE will confirm that it is ready to receive the email
- Copy the whole email, and paste in the chat as text
- AIDE will investigate it according to your request

<img width="972" height="323" alt="image" src="https://github.com/user-attachments/assets/55f0b5c1-d140-4267-94aa-5af7008056a4" />

Try the steps yourself, and you should receive a similar response to answer questions #1 and #2. While this email is trivial to analyse, note that well-trained LLMs are exceptional at detecting more sophisticated phishing emails, and do it much quicker than humans. Security teams use similar techniques to automate investigation of thousands of malicious events, scripts, and emails they are dealing with every day.

LLM for Security Research<br>
LLMs are also great at research and topic summarisation (you will need both on your cyber job very often). Let's say McSkidy wants to secure Wareville Harbour against an inevitable intrusion. How can she do that if time is limited and she has never secured harbours before? McSkidy can start from a bold LLM question like "What is Wareville Harbour?", and dig deeper prompt by prompt until the protection steps are clear. Let's do it step-by-step:

<img width="829" height="539" alt="image" src="https://github.com/user-attachments/assets/19faea1a-1fc1-43cd-b771-815e7ae908e8" />

Practice Steps

Ask the LLM the first question: What is Wareville Harbour?
- This will give you a rough idea of how the harbour operates
- Ask LLM: What services are most critical to protect there?
- The answer will summarise what to secure in the first place
- Finally, ask: How can attackers exploit each of these services?
- This will give you actionable instructions on what to prepare for

By following multi-stage prompting, you learned how the harbour operates, what exists there, what to protect in the first place, and how. This approach is much better than rushing straight to #3 because it helps you understand the problem first and better guide AIDE and spot its hallucinations. Remember that overtrusting AI without knowing the topic is very risky! Try the steps above yourself, and dig even deeper to answer question #3.

How Does AIDE Work?<br>
Where did AIDE learn about phishing analysis or the Wareville Harbour? Modern LLMs are trained on millions of documents about different topics, including malicious emails. LLMs can also use external search and "google" the question for you to get up-to-date information. For internal knowledge like Wareville's documentation, LLMs can be integrated with Google Drive, Gmail, Teams, and many other apps and look for answers there. The screenshot below is how it looks in ChatGPT (Apps/Plugins) and Claude (Connectors):

<img width="1217" height="345" alt="image" src="https://github.com/user-attachments/assets/5fa61ccb-4a30-4bc3-9b4d-9b9e808f16f9" />

