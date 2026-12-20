What is Living Off the Land?<br>
McSkidy has pulled a full week of antivirus alerts from Wareville Power Grid's fleet, spanning right up to the moment the lights went out, and finds  zero hits related to the intrusion. Nothing was flagged because the GET Bandits never dropped custom malware on disk. Every tool they used was already sitting on the machine, signed by Microsoft, and used by IT teams every single day.

This is Living Off the Land (LOTL): using legitimate, pre-installed, trusted operating system processes, often called LOLBins (Living Off the Land Binaries), to execute malicious code, move inside the network, or exfiltrate data, instead of bringing in custom malware. It's exactly the kind of quiet, patient tradecraft you'd expect from advanced attackers, like the GET Bandits.

Why it works so well against defenses:
- The process is digitally signed by Microsoft, or a trusted vendor. This can lure defenders into thinking that the execution is fully legitimate due to that signature.
- Traditional AV is signature-based. It looks for known-bad files, not known-good tools being misused.
- The activity blends into normal admin noise. The same tools system admins use for legitimate work (PowerShell, Command Prompt (CMD), Scheduled Tasks, certutil, rundll32, etc.).
- It leaves less forensic residue. No new executable to reverse-engineer, especially in fileless/memory-only attacks.

This doesn't mean it's undetectable; it means detection has to shift from "is this file bad?" to"is this normal tool being used in an abnormal way?". That shift in thinking is exactly what McSkidy needs right now, with the generator burning fuel and the clock running.

A living reference worth knowing: the LOLBAS project catalogs Windows processes with documented abuse potential (its Unix/Linux counterpart is GTFOBins). You won't memorize it. You'll learn to recognize the pattern of abuse, which is what this room focuses on.

From Phishing to Living Off the Land Execution<br>
It starts, as most intrusions do, with a phishing email, and this one is personal. Marge Reeves received the same town-wide "Winter Paid Leave Program" email as everyone else, but hers came with a link to "confirm" the details: a Wareville Paid Leave Claim Portal page asking her to verify she's human before viewing her payout confirmation.

The page shows what looks like an ordinary CAPTCHA: a checkbox reading "Verify you are human". Clicking it doesn't solve anything. It runs JavaScript code that silently copies a PowerShell command to Marge's clipboard, then swaps in "Additional verification required" instructions:

<img width="945" height="469" alt="image" src="https://github.com/user-attachments/assets/9a8f5dab-9c33-4aa6-95c0-0b6455d5515e" />

This is ClickFix. A fake-CAPTCHA with a "paste-and-run" social engineering technique. There's no exploit or malicious attachment for a mail gateway or AV to flag. Marge does exactly what the page says, and in doing so, runs the attacker's command herself, in her own user context, via the Windows Run dialog (Win + R). To make things worse, Marge is using the Administrator account for her daily work, so the payload runs in this context.

<img width="687" height="380" alt="image" src="https://github.com/user-attachments/assets/1d05d8d0-88fc-4db8-a9d0-23b70f6616fc" />

Investigating the Living Off the Land Execution<br>
Now that you understand how the attacker tricked Marge, we can start investigating what was executed on her machine. On the Windows host, open the event log file task3-logs.evtx on the Desktop screen. Inside this file we can see Sysmon event logs related to a process execution (Event ID 1) and a network connection executed by this same process (Event ID 3).

<img width="790" height="635" alt="image" src="https://github.com/user-attachments/assets/8b7db7a4-9f8d-40bd-85f5-fbd78692b6d3" />

Let's start by opening the Event ID 1 (process creation) event:

<img width="1171" height="551" alt="image" src="https://github.com/user-attachments/assets/98edbd1d-722c-4e3d-be6f-5b70eac02435" />

As you observed, the PowerShell process executed an encoded command that we can't read! This is a Base64 encoded command. You can decode it using tools, such as CyberChef using the recipe "From Base64" followed by "Decode Text" with the UTF-16LE (1200) encoding. After decoding it you should see the following command:

<img width="737" height="49" alt="image" src="https://github.com/user-attachments/assets/658841d1-15eb-41a3-8f89-aa576b42e44f" />

This is a classic PowerShell download. In plain terms, the code reaches out to the internet, grabs a code file, and runs it immediately. It hands that script to a command called Invoke-Expression (or IEX for short), which runs everything straight from the computer's memory.

Now, by opening the Event ID 3, you can confirm that the PowerShell command was successfully executed and made a network connection to the GET Bandits malicious server:

<img width="1054" height="410" alt="image" src="https://github.com/user-attachments/assets/3dcf234a-b80f-489f-b63f-60baa595ab84" />

Since the code is never saved as a file on the hard drive, a normal antivirus that checks files has nothing to catch. Before moving forward, let's review the signals you have spotted:

<img width="1194" height="314" alt="image" src="https://github.com/user-attachments/assets/b398beb6-b428-4471-a772-bbafe0c63b8f" />

<img width="504" height="122" alt="image" src="https://github.com/user-attachments/assets/8ad50245-2221-4ec7-a4c9-0736e2b8d575" />

<img width="594" height="451" alt="image" src="https://github.com/user-attachments/assets/fcba16e0-e9af-4570-a21b-2893b6b6000f" />

<img width="633" height="143" alt="image" src="https://github.com/user-attachments/assets/32506245-e4ec-4c3d-a2ab-323da28f9d75" />

<img width="648" height="343" alt="image" src="https://github.com/user-attachments/assets/6569b070-19ce-41bc-9170-f87e4fc3f920" />

cyberchef:

<img width="1391" height="484" alt="image" src="https://github.com/user-attachments/assets/e5a994c0-56c9-432c-ae66-a92e5bb6b4f8" />

<img width="680" height="122" alt="image" src="https://github.com/user-attachments/assets/5b4647cd-3a00-4ec6-b818-3e6d6927b156" />

Downloading Files with LOLBins<br>
The update.ps1 code the attackers used has only one job: to fetch the real second stage of the attack. To do this, it uses another LOLBin called certutil.exe.This is a normal Windows tool meant for working with certificates, but it also happens to be able to download files using a parameter called -urlcacheAttackers love tricks like this because the tool is already on the system and looks harmless, so it rarely raises alarms.

But certutil.exe is just one way to download files with a LOLBin. There are several other legitimate Windows tools that can do the same thing, such as:
- bitsadmin.exe: a tool for managing background file transfers (like Windows updates), which can be told to download a file from a web address.
- curl.exe: a legitimate download tool built into Windows, commonly used to grab files from websites.
- mshta.exe: designed to run HTML application files, but it can fetch and execute content straight from a URL

Investigating the Malicious Download<br>
Open the event log file task4-logs.evtx on the Desktop screen. Inside this file we can see Sysmon event logs related to the process execution (Event ID 1), the network connection executed by this same process (Event ID 3), and the file download in the host (Event ID 11).

<img width="796" height="636" alt="image" src="https://github.com/user-attachments/assets/3ef8320e-2273-4c23-9ff4-d43838d604ea" />

Start with the Sysmon Event ID 1 (Process Creation) log event:

<img width="1073" height="493" alt="image" src="https://github.com/user-attachments/assets/6f85901a-7a7b-45f0-b262-4d4806888497" />

Seconds later, the same process successfully made a network connection. Look at the Sysmon Event ID 3 (Network Connection) log event:

<img width="949" height="408" alt="image" src="https://github.com/user-attachments/assets/57e4680e-870b-49fa-8359-8f1e0360d2a1" />

Lastly, a file was created in the system, matching the target file in the attacker's web server, indicating the file download was successful. Look at the Sysmon Event ID 11 (File Created) log event:

<img width="960" height="201" alt="image" src="https://github.com/user-attachments/assets/bb9245cf-2cca-4c13-88ae-90fbf62769f1" />

certutil.exe is genuinely used by legitimate sysadmins. If you only look at the process name, you will never suspect that this can be an attack. You need the combination of parent process, arguments, and destination address to make the call and spot the attacker using a legitimate tool to download their malicious code.

<img width="640" height="176" alt="image" src="https://github.com/user-attachments/assets/53494f0d-f490-449f-a5d6-7c15b2686524" />

<img width="642" height="335" alt="image" src="https://github.com/user-attachments/assets/38d55ffd-f804-4344-87df-9176af45ec95" />

<img width="470" height="148" alt="image" src="https://github.com/user-attachments/assets/8e82c28e-8ed5-4ecf-b476-f655fd23c865" /><br>

<img width="359" height="232" alt="image" src="https://github.com/user-attachments/assets/1f766702-3513-4edc-8595-eb9f1dfd40e7" />

Keeping Access Using LOLBins<br>
With stage2.exe staged in C:\Windows\, the GET Bandits need it to survive a reboot or a cleanup attempt. This is called persistence, and to achieve it they register a scheduled task, another everyday admin tool disguised to blend in.

A scheduled task is just a job Windows runs automatically at a set time or event, like when the computer starts up or a user logs in. Windows and businesses use them constantly for harmless things like nightly backups. The catch is that attackers can create their own task to quietly relaunch their malware, so even after a reboot or a kill, it simply starts back up.

Investigating the Malicious Scheduled Task<br>
Open the event log file task5-logs.evtx on the Desktop screen. Inside this file we can see Sysmon event logs related to the process execution (Use a filter to show logs with Event ID 1).

<img width="793" height="635" alt="image" src="https://github.com/user-attachments/assets/1a65bb98-16ce-4516-8651-6d699e8fd118" />

As you can see below, the attacker created a scheduled task, with a similar name to a legitimate Windows update process, to run every time a user logs on:

<img width="1074" height="499" alt="image" src="https://github.com/user-attachments/assets/4d401fde-1363-4ef6-aab5-91aedc8b9fd6" />

Wrapping it up<br>
Back at the SOC hall, McSkidy now has what she needed: a full picture of how the GET Bandits got a foothold at Wareville Power Grid, all without tripping a single AV alert, or even using any shady tools. Let's recap how the attacker used legitimate Windows utilities to compromise the infrastructure:

<img width="740" height="318" alt="image" src="https://github.com/user-attachments/assets/c475649a-0906-4f99-86de-4bb28d6afcbb" />

