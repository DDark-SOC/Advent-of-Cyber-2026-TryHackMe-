Race Conditions

What Is a Race Condition?<br>
Before investigating the portal, it helps to understand the bug through a simpler example. Imagine that McSkidy has baked one final Christmas cookie and left it inside the SOC Hall. Two elves try to claim it almost at the same time. Each request first checks whether the cookie is still available, and because the system has not yet recorded the first claim, both checks return yes. The result is that both elves are told they have successfully claimed the same cookie, even though only one exists.

<img width="690" height="404" alt="image" src="https://github.com/user-attachments/assets/8f907b69-2e5d-4e1d-8a69-1336012d5355" />

This is the basic idea behind a race condition: multiple requests interact with the same resource before the application finishes updating its state. In a web application, this often involves checking whether an action is allowed, acting, and then recording the state change. Each step may appear correct in isolation, but the timing between them can allow an action that should happen only once to occur multiple times.

In the Wareville Incident Review Portal, the backend follows a similar sequence:
1. Check whether the report already has an investigation token.
2. Generate the investigation token.
3. Mark the report as processed.

The GET Bandits are not manipulating the AI-assisted reviewer. The classifier analyses the report and recommends whether an investigation token should be issued, but the backend controls token creation.

The race condition occurs because multiple requests can pass the initial check before the report is marked as processed, allowing more than one token to be generated.

<img width="623" height="426" alt="image" src="https://github.com/user-attachments/assets/59660972-8905-4293-a651-6af4288f704a" />

Exploring the Portal<br>
Open the Wareville Incident Review Portal at http://MACHINE_IP/ using the browser in the AttackBox. The portal should display a suspicious report that the AI-assisted reviewer has classified as high risk:

<img width="851" height="87" alt="image" src="https://github.com/user-attachments/assets/64e885fe-52e8-4dc6-89f4-b44a3007f466" />

The recommendation is advisory; the backend still determines whether a token can be created. Click Issue Investigation Token once. If the request is approved, the portal generates a temporary token, and the report status changes from:

<img width="271" height="70" alt="image" src="https://github.com/user-attachments/assets/2e8eb55f-98df-49cc-a498-649ccf96e4fa" />

Click Issue Investigation Token again. The backend should reject the second attempt because the report already has a token. This confirms that the application prevents duplicate tokens when requests are processed sequentially.

Before continuing, click Reset Lab to restore the report to its initial state and verify that the investigation token has been removed. You are now ready to investigate what happens when multiple requests arrive almost simultaneously.

Finding the Sensitive Request<br>
When you click Issue Investigation Token, the browser sends a request to the portal's backend. In simple terms, the request tells the server to perform the token-generation action:

<img width="303" height="38" alt="image" src="https://github.com/user-attachments/assets/55f0263c-dbae-4eaf-bde0-ece6b4d11faa" />

Let's break it down:
- POST tells the server to perform an action that may change application data.
- /api/reports/12/issue-token identifies the token-generation endpoint.
- 12 is the ID of the report being processed.
- The response contains the newly generated investigation token.

Before this request, the report has no token. After the request, the report should have exactly one token and be marked as processed.

Sending Concurrent Requests<br>
Now let's test what happens when multiple requests reach the backend almost simultaneously.

Instead of clicking the button repeatedly, use this Python script from the AttackBox:

<img width="684" height="390" alt="image" src="https://github.com/user-attachments/assets/c43e52a1-7055-44f0-b87d-e00673e0b9e3" />

The script sends ten requests concurrently, attempting to trigger the token-generation action before the backend updates the report state.

After running it, return to the portal, refresh the report, and inspect the Token History table.

In a correctly protected application, only one request should generate a token. In the vulnerable portal, multiple requests may succeed, allowing several valid investigation tokens to be created for the same report.

<img width="669" height="410" alt="image" src="https://github.com/user-attachments/assets/0be0ab84-66d7-4118-9776-ff68895adba8" />

What Happened?

<img width="1087" height="806" alt="image" src="https://github.com/user-attachments/assets/e63cd2cc-6a9f-413b-9367-240792f0aa34" />

How Do We Fix It?<br>
Preventing this race condition requires the backend to enforce the token-generation rule safely, even when multiple requests arrive simultaneously.

Common mitigations include:
- Atomic operations: Handle validation and state changes as a single indivisible operation, preventing other requests from interfering between these steps.
- Database locking: Coordinate concurrent access to prevent multiple requests from processing the same report simultaneously.
- Transactions and uniqueness constraints: Maintain consistent database records and enforce the one-token-per-report rule.
- Idempotency controls: Ensure that repeated requests for the same logical operation do not generate additional tokens.

Regardless of the mitigation used, the backend must guarantee that only one investigation token can be issued per report, even under concurrent requests.

<img width="660" height="383" alt="image" src="https://github.com/user-attachments/assets/d370c318-2db8-41f1-b16a-ad8ebc895fe8" />

