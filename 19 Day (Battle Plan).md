The Signed Brief

McSkidy was certain the GET Bandits had attacked Wareville, and on the surface the evidence agreed with her. Echo walks into the operations room, places a single sheet of paper on the desk and asks her to read it before deciding anything.

"You attacked Wareville," McSkidy said.

"We tested Wareville," Echo replied. "The permission is what separates a security test from a crime. Let's check it before I show you the plan."

That sheet of paper is the whole difference. An authorised security test carries written permission from the owner of the systems being tested, and without it the very same actions would be a crime, however skilled the person performing them. Technical ability does not grant permission; only the system owner and a written scope can do that.

Three parts of the brief matter most, and we will keep them in view for the rest of the room:
- The goal states what the owner wants tested.
- The scope states which systems and actions are allowed, and which are forbidden.
- The stop condition states when the tester must stop, even when they could keep going.

Here is the brief Echo hands over:

<img width="778" height="249" alt="image" src="https://github.com/user-attachments/assets/12266506-d4f1-424d-81a9-ecf3b44d9be2" />

The permission covers one controller and the approved route to it, one listener address and one reversible effect lasting no more than 60 seconds. Everything else in Wareville, including the live production grid that keeps the lights on, is outside the agreement.

The GET Bandits signed this contract together, but Echo tells McSkidy that Techo broke it while the test was running. He cut the town's power and attacked systems the council never put in scope, residents' data among them, and Echo has been fighting him over it.

"Every move I made stayed inside that scope, and Techo stopped respecting it," Echo says.

The Attackers Method

<img width="1202" height="329" alt="image" src="https://github.com/user-attachments/assets/af6af766-d551-4015-be6e-c148b265421d" />

With permission settled, Echo explains the part beginners find most surprising. A skilled tester does not start with a favourite tool and hunt for somewhere to point it. They start with the goal, then let each piece of information decide the next move.

Our goal is already fixed by the brief: find out whether an approved account can interrupt the training controller. From here, every action should either answer a question about that goal or move us closer to proving it, and an action that does neither is wasted effort that adds risk on a real engagement.

Two terms carry the rest of the room. Reconnaissance means gathering useful information before any active testing, so that we act on evidence rather than guesses, and it can reveal a reachable sign-in page, an exposed service or another route into the approved target. Those reachable places, taken together, are the target's attack surface.

The Operation Board lists the method as six steps, and the rest of the practical follows them in order:
1. Confirm permission. Establish who authorised the work, which systems are in scope and which actions are forbidden. Where permission is missing or unclear, do not begin.
2. Define the goal. Turn the brief into one precise question. Here that question is whether the approved account can interrupt the training controller.
3. Gather information. Carry out reconnaissance by reviewing what the assessment supplied before testing anything.
4. Build and test a path. Choose the smallest safe action that answers the current question, then read the evidence before deciding what follows.
5. Prove impact safely. Demonstrate the risk using the least harmful and most reversible action the brief allows.
6. Restore, stop and report. Return the system to its original state, stop once the agreed proof exists, and tell the owner what the evidence supports.

Steps 3 and 4 repeat. Each new piece of evidence decides the next question, which is why an attack path is built rather than guessed, and why it changes direction whenever the evidence points somewhere new. Steps 5 and 6 exist to stop a successful test from turning into an uncontrolled incident.

Let's watch a single turn of that loop against a different goal, so the shape is clear before we apply it:

<img width="681" height="170" alt="image" src="https://github.com/user-attachments/assets/55112ae6-e8d2-4865-9c74-c73079dec6ba" />

Nobody in that example scans every Wareville system, guesses passwords or browses unrelated files, because each action answers one approved question and the stop condition keeps curiosity from quietly widening the assessment.

Optional context: MITRE ATT&CK is a public catalogue used to describe attacker behaviour, and it can help us name activities such as reconnaissance and impact. Treat it as a reference rather than a checklist, since real intrusions use only the parts that fit.

Build the Attack Path

<img width="1183" height="476" alt="image" src="https://github.com/user-attachments/assets/15d3907c-5637-4ecf-845d-b44e82d1cc43" />

Decision 1 settled the target back in Task 1, and the goal has been fixed since the brief was signed. Decisions 2 to 4 on the Operation Board build the route to that target, and each one maps onto a step of the method we have just read, so let's connect every choice to its step rather than guessing what a fictional attacker might do.

Decision 2: Gather Information<br>
What we know: GRID-TRAIN-01 is in scope, but nothing yet tells us how an approved tester reaches it.

What we need to learn: Which authorised route reaches the training controller?

Reviewing the supplied diagram and training portal answers exactly that question and stays inside scope. If we scanned every Wareville service, we would create noise across systems the brief never authorised, and the board refuses password guessing against the production grid because it is intrusive and out of scope. Choose the supplied material, and the sign-in page joins the evidence board.

Decision 3: Build the Path<br>
What we know: The training portal exposes a grid-operator sign-in page, and the brief supplies both the test-grid-operator account and TBFC-LAPTOP-07.

What we need to learn: Can the approved account reach the controller?

Use the supplied account from the approved laptop. Stolen credentials from another website were never authorised, and asking a real employee for their password would pull somebody outside the assessment into it.

Decision 4: Test the Path<br>
What we know: The approved account reaches the training controller.

What we need to learn: Can the controller communicate with the approved assessment listener?

Send three harmless test signals to 10.10.24.19, which confirms the path without changing anything on the controller. A random internet address is outside the agreed scope, and changing the production controller configuration could take a live service down.

The Path So Far<br>
We have not proved the impact yet, but the evidence has assembled a controlled route:

<img width="397" height="123" alt="image" src="https://github.com/user-attachments/assets/de36f797-f6cd-471a-909a-57a530d9add7" />

Every arrow exists because the previous action produced evidence for it, and none of it was known when we started, which is the difference between building a path and guessing one.

Prove the Risk then Stop

<img width="1188" height="356" alt="image" src="https://github.com/user-attachments/assets/72883da8-1836-4252-acc7-32c79d583fc8" />

The path works, but reachability on its own does not answer the owner's question. The goal asks whether the approved account can interrupt the simulated heartbeat, so we now need to prove that impact without turning a controlled test into damage

Proof, Not Damage<br>
Beginners often assume a convincing test has to break something, and the opposite is closer to the truth. The owner has already agreed what the tester may affect, so the work is to find the smallest action inside that allowance which still answers the question, and then to be able to undo it. Two properties decide whether an action is safe enough to serve as proof:
- Reversible. The tester can return the system to the state it was in before, using an action they control.
- Proportionate. The effect is no larger than the evidence requires, and it lasts no longer than the brief permits.

Pausing a simulated heartbeat for under a minute satisfies both, while deleting a configuration file satisfies neither, even though either action would show that the account has power over the controller. Choosing between them is a professional judgement rather than a technical one.

Decision 5: Prove Impact Safely<br>
A heartbeat is a small, regular signal a device sends to say it is still healthy, and monitoring systems raise an alert when it stops arriving. The brief permits exactly one short, reversible action against it: pause that heartbeat for no more than 60 seconds. Deleting the controller configuration would certainly demonstrate impact too, yet it would be destructive, unnecessary and well outside the permitted action, and testing the live grid would leave scope altogether.

On the board, pause the simulated heartbeat, and the evidence board records the interruption at 08:14. That single observation answers the owner's question, because an approved operator account can affect the availability of the controller.

Decision 6: Restore and Stop<br>
The brief allows the heartbeat to stay paused for no more than 60 seconds, and it is still paused while we decide what comes next. The assessment question has been answered and the interruption is recorded, so exploring any further would not strengthen the finding.

Select Restore the heartbeat, record proof and stop on the board. If we explored other town systems while access happened to be available, or downloaded the training records, we would add risk without answering another authorised question. The test ends with the heartbeat back inside the 60 seconds the brief allows.

The operation record now reads:

<img width="977" height="224" alt="image" src="https://github.com/user-attachments/assets/e06ef222-6fdf-4c56-ad68-56261241020e" />

Report What the Evidence Shows

Testing only becomes useful when the owner can see what was demonstrated and what to do about it. A concise security finding usually carries five parts:
- Finding: the weakness or behaviour that was demonstrated.
- Evidence: the observation that supports it.
- Impact: what could happen if the weakness were misused.
- Recommendation: a practical action that would reduce the risk.
- Limitation: what the assessment did not test or prove.

<img width="1164" height="245" alt="image" src="https://github.com/user-attachments/assets/3f419fb9-559d-45a4-b67d-2f02f90915cb" />

Echo's report stays strictly inside what the evidence supports, and the limitation line is what keeps it honest:

<img width="823" height="143" alt="image" src="https://github.com/user-attachments/assets/10196ea0-166b-4426-9d95-30280da9f5a9" />

On the board at Decision 7: Report, assemble the finding using the recorded interruption as the evidence and the account-permission review as the recommendation. The option claiming the GET Bandits broke into the live production grid has to be rejected, because nothing in Echo's record supports it.

For McSkidy, the record also clears Echo's test: its 08:14 row shows the training grid's heartbeat interrupted and then restored, and no row reaches WAREVILLE-GRID-PROD. The authorised test did not black out the town, and while the record cannot say who did, McSkidy has Echo's account of Techo for that, which stays out of the council's report.

The Complete Method<br>
The debrief screen lays the whole operation out in one view, where every action answered a single question in order, and that sequence is the method itself:

<img width="1156" height="417" alt="image" src="https://github.com/user-attachments/assets/416c6000-32ec-468d-afd8-aad868bbc76d" />

The Scope Line, One Last Time<br>
As the report closes, a new card appears on the board under Techo's name:

<img width="307" height="113" alt="image" src="https://github.com/user-attachments/assets/17089709-aac6-4ae6-9b50-650851f54b70" />

The board refuses to add that card to Echo's authorised path, for the same reason we started with in Task 1. The signed scope covers the training controller and nothing else, so testing the live production grid has no permission behind it, whatever Techo believes he might find there. Select Block and warn Echo, and Echo confirms the card was never part of the assessment.

Techo Cuts Contact<br>
With the card blocked and Echo warned, Techo cuts contact with Echo completely and carries on attacking Wareville with no signed scope behind him. McSkidy and Echo both want him stopped, and in Day 20, they will go after him together.

