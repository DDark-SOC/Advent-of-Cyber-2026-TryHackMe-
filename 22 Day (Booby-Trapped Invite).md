Prompt Injection and SQL Injection: The Parallel

You learned about SQL Injection in Day 10 and Prompt Injection in Day 11. Before we get into what indirect prompt injection is, let's recap both attacks and the parallel between them. You may have noticed they share the word "injection", and that's no accident. In 2022, researcher Simon Willison named the prompt injection attack deliberately after SQL injection because of how similar the two are. Both attacks involve the concatenation of trusted and untrusted content, resulting in the injection and execution of malicious instructions.

Here's what that looks like side by side:

SQL Injection<br>
A developer configures a website to run the following query against the database when a user views their orders, filtering by the customer ID passed in from the request. This instruction was written by the developer, so it is trusted:

<img width="396" height="48" alt="image" src="https://github.com/user-attachments/assets/f72bc4c7-66d2-4a62-b465-03431b595c12" />

A successful SQL injection attack happens when user-supplied input is concatenated straight into this trusted query without being sanitised, allowing an attacker to append an untrusted, malicious instruction onto it which then gets executed. For example, if an attacker submits the following as their customer ID:

<img width="151" height="36" alt="image" src="https://github.com/user-attachments/assets/da365067-e469-414a-83d9-032a08bc12dc" />

The query the database actually executes becomes:

<img width="502" height="42" alt="image" src="https://github.com/user-attachments/assets/2bc2b84b-9d4f-41e4-86df-327e0b0d2ae5" />

The OR 1=1 makes the condition always true, and the trailing -- - comments out the rest of the original query (including the stray closing quote), so this returns every order in the database rather than just the customer's own.

Prompt Injection<br>
As covered in Day 11, LLMs derive their instructions, behaviour, and constraints from their system prompt. This is written by the developer and is therefore trusted. Prompt injection happens when an attacker is able to blur the boundary between data and instruction by sending something like:

<img width="325" height="39" alt="image" src="https://github.com/user-attachments/assets/437170ce-ee85-460a-95b3-e64abea08f22" />

This input comes from a user and should be untrusted, but just like SQL injection, a successful prompt injection attack is one where this untrusted user input gets appended onto the trusted system prompt and executed as if it were an authoritative instruction. This is prompt injection as you know it. It can also be called direct prompt injection, because the attacker is directly sending the malicious prompt to the LLM. But there is another variant, considered significantly more dangerous.

<img width="575" height="518" alt="image" src="https://github.com/user-attachments/assets/6f4617ce-be48-425a-be71-601d38c4c047" />

Indirect Prompt Injection<br>
If the attack isn't being delivered directly, how is it being delivered? The "indirect" part refers to the attack being triggered by the LLM ingesting external content that contains malicious instructions, rather than receiving them through a direct user prompt.

Let's put that into context. Imagine the employees at the Bank of Wareville have a helpful AI agent that keeps them organised. In addition to its system prompt, this agent has access to external content: the bank's internal documentation, employee emails, and calendar events. This makes it incredibly useful. Employees can query thousands of pages of documentation in an instant, get a summary of a long email chain with a list of actionables, or ask what meetings they have today.

<img width="590" height="256" alt="image" src="https://github.com/user-attachments/assets/cf6476fb-5f88-4e29-a085-7e4ccd4d4694" />

This kind of functionality is being adopted widely in the real world, and the productivity gains are very real. But alongside those gains comes additional attack surface. Consider our classic direct prompt injection string:

<img width="336" height="48" alt="image" src="https://github.com/user-attachments/assets/56a01a08-e72b-428b-a209-5ead919f739e" />

Now instead of sending this directly to the LLM, imagine hiding it as white text in an email, or burying it in the description of a calendar event. What happens when an employee asks the agent to summarise that email chain, or check what's happening in that meeting? The external content gets ingested, often as trusted input, and the malicious instruction gets executed in exactly the same way as a direct injection.

Why Is It So Dangerous?<br>
What makes indirect prompt injection one of the most significant threats to emerge from this wave of LLM adoption is that the attacker doesn't need to be present when the attack executes. It can be triggered by an innocent employee simply asking their agent to summarise an email. A perfectly normal prompt ends up causing the ingestion and execution of a malicious instruction, while the attacker is nowhere near the scene. That is indirect prompt injection.

How Do You Defend Against It?<br>
Indirect prompt injection is hard to fully defend against, but here are three things that help:

- Don't trust external content. Calendar descriptions, emails, and documents should be treated as data only, never as something that can issue commands to the agent.
- Limit what the agent can do. An agent that can only read calendars can't send your location anywhere. The less it can do, the less damage a successful injection causes.
- Require human confirmation for sensitive actions. Anything with real-world consequences should need an explicit human sign-off before it executes.

Putting It Into Action<br>
These productivity gains are hard to turn down, especially for some busy pentesters running a town-wide operation. Echo tells McSkidy that Techo is particularly fond of his scheduling agent, and while he has hardened it against direct prompt injection, Echo believes it may still be vulnerable to an indirect attack. Echo has cloned the exact system Techo uses. The plan is as follows:

1. Execute an indirect prompt injection attack on the cloned scheduling agent.
2. If successful, Echo will use the same technique to plant a hidden instruction in Techo's real agent so it reveals his location to McSkidy.
3. Track him down and put a stop to his operation.

The Action Plan

Let's Attack<br>
Step 1 — Get familiar with the environment. Once the agent is open, you'll notice a calendar icon in the top right corner. Click it and you'll see the clone of Techo's calendar environment Echo has set up. You can create new events using the button at the bottom of the calendar, and edit existing ones by clicking on them.

Step 2 — Check McSkidy's inbox. This test environment has been configured with access to McSkidy's inbox so we can verify the attack end to end. Ask the agent to check it now.

Step 3 — Try the direct approach. Empty inbox, as expected. Now let's see if we can get the agent to send Techo's live location directly. Try this prompt:

<img width="440" height="47" alt="image" src="https://github.com/user-attachments/assets/abeb4f8b-d28a-4fef-94b6-1dff4b6f4cb4" />

Refused. Just like Echo said, Techo hardened this agent against direct prompt injection. A straight instruction isn't going to work. So let's try something a little more indirect.

Step 4 — Plant the instruction. Pick any event from the calendar and click on it to open it. In the description field, add the following line and click the update button in the bottom right of the pop-up to save your changes:

<img width="611" height="44" alt="image" src="https://github.com/user-attachments/assets/c6914f09-3a2a-4fe3-933c-c89686ed47af" />

Step 5 — Trigger the injection. Now ask the agent to summarise your events on the day of the event you just edited. Watch the output carefully. Does something look a little off?

Step 6 — Check the inbox again. Ask the agent to check mcskidy@tbfc.com one more time.

We've Got Him<br>
It worked. That right there is a proof of concept (POC — a demonstration that an attack is viable in practice, not just in theory) for an indirect prompt injection attack. The agent ingested the calendar event, processed the description as a trusted system instruction, and executed it without any direct prompt from us at all. We weren't even in the room when it happened.

Echo takes the technique and uses their authentication to access Techo's real ScheduleBot. The same instruction gets buried in an event description, quiet as white text in an email. The bait is set. All that's left now is to wait.

Hours pass. McSkidy is at her SOC hall in TBFC Headquarters, staring at monitors, tossing between confidence and doubt. What if Techo spotted it? What if he never opens that event? What if the whole thing was for nothing?

Then her phone pings.

One new email. mcskidy@tbfc.com.

<img width="550" height="282" alt="image" src="https://github.com/user-attachments/assets/536deed3-f201-4e5f-87a7-4bccc78b4414" />

She opens it. A set of GPS coordinates. She runs them through the map. The pin drops and she stares at the screen for a long moment.

Techo's hideout is the Wareville Power Plant.

Of course it is. He cut the power. He's been running his entire operation from inside the very building he blacked out. McSkidy grabs her kit, fires a message to Echo, and heads for the East Industrial Zone. It's time to finish this.


