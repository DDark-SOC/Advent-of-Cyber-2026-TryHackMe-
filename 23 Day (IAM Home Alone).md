<img width="1845" height="892" alt="image" src="https://github.com/user-attachments/assets/261ce4d8-0a95-47ca-a6c2-01a58b9d6a54" />

Enumeration

"I am logged in!" McSkidy says. "Most likely, Techo ignored it as a service account. Now what?"

"Now we go on the offense," says Echo, smiling. "Before you touch anything, look around. Let's see what we can do and what we can leverage."

<img width="683" height="484" alt="image" src="https://github.com/user-attachments/assets/ace2c2da-168b-45d5-9e6e-4bd645f5ab36" />

Looking Around<br>
In the AWS Console, search for IAM and open the service.

<img width="819" height="223" alt="image" src="https://github.com/user-attachments/assets/b4d3baae-4ae4-407d-ac64-29769115fbaa" />

Click IAM users in the left-hand menu.

<img width="809" height="477" alt="image" src="https://github.com/user-attachments/assets/feacbf2a-3425-4007-b1c6-099d56b924d0" />

Theory: An IAM user is an identity in an AWS account, something a real person can sign in as. Every user can have permissions attached directly or through a group.

"Huh, that's my account, yours, and his. Our accounts have no policy attached and no group assigned. Locked out indeed," says McSkidy, pointing at the screen.

Temporary Permissions<br>
"Let us start from your temp account and see what we can work with," says Echo.

In the users list, click the entry matching the provided user. Open the Permissions tab, then expand the attached lab policy. Look for the sts:AssumeRole entry and note down the role name.

<img width="806" height="652" alt="image" src="https://github.com/user-attachments/assets/e438bf09-469e-434c-a1f1-96ec8a759cbb" />

"There," says Echo. "One real permission we might use: sts:AssumeRole and it is scoped to one role."

<img width="770" height="804" alt="image" src="https://github.com/user-attachments/assets/b1ab0b6b-e935-4031-9c5e-cd2b763699a7" />

<img width="897" height="483" alt="image" src="https://github.com/user-attachments/assets/01b8695c-9094-447a-9a99-5a4bffc401ec" />

Finding a Way

"The policy states that I can assume some role. What actually is a role in this case?" McSkidy wonders.

"Different kind of identity," Echo says. "You do not log in directly, you become it, temporarily, if something already trusts you to."

Theory: A role is an identity with its own permissions, but no password or login of its own. Instead, its trust policy lists exactly who is allowed to "become" it: a user, another role, or an AWS service. That's the key difference from a user: a role always has to be handed to you by something that trusts you.

Tracking Down the Role<br>
In the IAM Console, click Roles in the left-hand menu, and search for a role name that matches the role in the policy.

<img width="807" height="414" alt="image" src="https://github.com/user-attachments/assets/1ae2ea71-9921-414e-b454-80f35dc15a16" />

Click the role. Then, in the Permissions tab, expand the attached policy.

<img width="800" height="667" alt="image" src="https://github.com/user-attachments/assets/dd41703b-33a4-4546-a938-be29d1a6c550" />

Navigate to the Trust relationships tab and look at the trusted entities. This should match your temporary user.

<img width="810" height="402" alt="image" src="https://github.com/user-attachments/assets/80345518-8114-4d63-a133-fa73df974c0c" />

"There you go!" Echo says. "You have permission to read a specific bucket and the appropriate trust."

<img width="838" height="644" alt="image" src="https://github.com/user-attachments/assets/0b3c3ccc-eb44-4ffc-b2da-a98d9b4e30a5" />

Escalation

"Alright," says Echo. "Time to actually become it. Or better said, time to switch roles."

Theory: Switch Role (the console version of sts:AssumeRole) temporarily swaps your active permissions for a role's, without logging out. Everything you do next happens as the role instead, until you switch back or the session expires.

Becoming the Auditor<br>
Click the account menu in the top-right corner of the console, then Switch Role.

Info: If multi-session is turned on, you can first click the Turn off multi-session support button and log in again with the provided credentials.

<img width="275" height="541" alt="image" src="https://github.com/user-attachments/assets/396123e9-8932-43f6-a1f5-50b570098db3" />

Fill in your own account ID and the role name you found, and confirm. Optionally, you can also customize the displayed name and color.

<img width="804" height="552" alt="image" src="https://github.com/user-attachments/assets/18a6dcba-097a-4f7d-9693-be40afd97db2" />

"You're in. Now look for anything useful with your newfound role. Remember that you have S3 permissions now, so better start from there."

Into the Vault<br>
Search for S3 and open the service.

<img width="801" height="252" alt="image" src="https://github.com/user-attachments/assets/e26d7704-5b12-4956-99fd-f32ea55e25bb" />

There is one bucket in the account. Click on it.

<img width="805" height="355" alt="image" src="https://github.com/user-attachments/assets/31514827-d91e-41df-81c9-98335ba574c0" />

Theory: The S3 service stores files as objects inside buckets. If a role's permissions allow it, you can open a bucket in the console the same way you'd browse a folder, and download or preview any object inside it.

Ensure you open and note down the value from password.txt as you will need it later.

<img width="814" height="124" alt="image" src="https://github.com/user-attachments/assets/f47d5103-c9aa-4321-8fcc-3319131d90c3" />

"Notes, status log, access code..." McSkidy reads them over. "And also this ops-access one: Ops role for Power Plant systems."

"That sounds interesting, let's have a look."

Open the ops-access.txt file in the bucket, and note down the role name. Navigate back to the IAM service and Roles.

<img width="809" height="415" alt="image" src="https://github.com/user-attachments/assets/24edd56c-d476-4e9f-8576-70c744dddec4" />

Look at the permissions for the second role, like you did before.

<img width="808" height="644" alt="image" src="https://github.com/user-attachments/assets/23270597-f037-4213-9a89-79bd4ce2e4d1" />

"Yes, this helps us move forward, you can actually run a Lambda function," adds Echo.

Becoming Ops<br>
Switch role again, this time using the new role name from the S3 file.

<img width="808" height="559" alt="image" src="https://github.com/user-attachments/assets/e1e2d60a-f269-4444-81c0-0f222f48940c" />

"Ok, now what? This hopping around is confusing me," says McSkidy, shrugging.

Unlock<br>
"Ha-HA, ops role can actually do something. And we found a password to work with," exclaims Echo.

Find the Control Function<br>
Search for Lambda and open the service.

<img width="813" height="329" alt="image" src="https://github.com/user-attachments/assets/0d1c1169-dc33-4d41-a9dc-653978e2288c" />

Click on the PowerPlantUnlock function, then click the Test button and create a new test event.

<img width="810" height="432" alt="image" src="https://github.com/user-attachments/assets/6dc8ed67-67e3-4b27-a0aa-c6a63ad95379" />

Theory: AWS Lambda runs a small piece of code on demand, without you managing a server. The console's Test form lets you run that code directly, feeding it whatever input you want and watching what it returns.

"Let's just try and run it, see what happens," says McSkidy.

In the test event window, insert a name for the event, clear the values between the curly brackets, click the Save button, and then click the Invoke button.

<img width="532" height="590" alt="image" src="https://github.com/user-attachments/assets/ad2acf25-c287-41fb-b849-65ef714a07ef" />

<img width="697" height="347" alt="image" src="https://github.com/user-attachments/assets/808fa913-9e9d-4a5c-9fe3-06c8a017627e" />

"Try the password we just found," confirms Echo.

Unlocking the Plant<br>
Change the test event to include the access code you found. The input should look like the code snippet below, replacing the redacted part. Then invoke the function again, this time with a new input.

<img width="685" height="117" alt="image" src="https://github.com/user-attachments/assets/da394b32-4f3c-45fa-825b-e782ea8a53ff" />

They hear a rumbling coming from the Power Plant. Something is happening.

<img width="679" height="339" alt="image" src="https://github.com/user-attachments/assets/d54069d0-c159-4acc-9a65-4e4fd290da0a" />

"That's it. We did it," McSkidy breathes. "We have unlocked everything."

<img width="453" height="102" alt="image" src="https://github.com/user-attachments/assets/83914b35-1d11-48dc-a498-dc9eaa21a2ff" /><br>

<img width="450" height="525" alt="image" src="https://github.com/user-attachments/assets/446dd5f5-b39b-450b-b092-ffbf719fc61e" />
