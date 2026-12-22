The Final Stand Begins

The SOC hall goes quiet for exactly one second. Echo has just dropped the truth McSkidy waited all December to hear: the phishing wave, the break-ins, the GET Bandits picking Wareville apart endpoint by endpoint, all of it was a single authorized penetration test, signed off one sleepless night by a TBFC employee who then took the holiday and forgot the whole thing. Every intrusion had been authorized.

Then a monitor behind them flares red. TECHO: ROGUE. Echo's own partner, seeing just how wide open Wareville truly was, has swapped the white hat for a black one. This time the attack is real, and it is already underway.

A second name lights up on the same monitor: techo-relay. It is the same grid relay box the GET Bandits held during the town-wide blackout weeks ago, the one McSkidy fought so hard to take back. Echo never got around to decommissioning it, and Techo has quietly reclaimed root on it while everyone thought that case was closed. He has not pulled the trigger yet. Wareville survived one blackout already; nobody wants to find out what a second one, aimed on purpose this time, looks like.

<img width="664" height="750" alt="image" src="https://github.com/user-attachments/assets/7f86ec2b-4fef-4719-9f0b-45e0f058b30e" />

Where You Come In<br>
This is the final stand, and you are playing McSkidy with Echo at your side. She has fought the GET Bandits for three weeks now, sometimes defending, sometimes striking back. Now the two of you go on the offensive together, because the fastest way to keep Techo from finishing what he is threatening on techo-relay, and corner him for good, is to break into the infrastructure he is running from.

Echo has already done the hard part of getting you a way in. On techo-relay, we hold a foothold: a working login for a low-privilege account, bandit-hunter with the password CatchMeIfYouCan. That sounds like a win, and it is a start. But a login to an ordinary account is not the same as control of the machine. The grid override Techo is holding as leverage, and the files that will tell us where he went next, sit behind admin-only permissions we do not have yet.

From Foothold to Root<br>
What if the program you trust to safely become an administrator was itself the way in? And what if a flaw exactly like that sat hidden in the default install of every major Linux distribution for over a decade before anyone noticed?

That is not a hypothetical. In 2022, researchers disclosed PwnKit (CVE-2021-4034), a bug in pkexec, part of the polkit toolkit, which ships by default on every major Linux distribution and quietly runs with full administrator power. Any ordinary user could turn it into complete control of the machine, and the flaw had been sitting there, in those default installs, since 2009. The danger was already on the box. Nobody had to break in. They just had to know it was there.

<img width="685" height="765" alt="image" src="https://github.com/user-attachments/assets/0bf4f73e-ba4d-4f0d-aba3-795795fd8423" />

From Foothold to Ownership<br>
As we mentioned in the previous task, McSkidy already has a foothold on Techo's relay box: a working login as the low-privilege bandit-hunter account. That is a real achievement, but it is not the same as owning the machine. A foothold lets us run commands as one ordinary user. Ownership lets us read, change, or destroy anything on the system.

Privilege escalation is the bridge between those two states. It is the act of moving from a lower-permission account to a higher-permission one by abusing a flaw or a leftover misconfiguration. Local privilege escalation, the kind this room covers, means climbing that ladder on a machine we are already on.

That climb can go in two directions. Sometimes you move straight up, from an ordinary account to the admin account on the very same machine; that is vertical privilege escalation. Other times you move sideways, from one ordinary user's account into a different account at the same permission level, to reach files or systems only that second account can see; that is horizontal privilege escalation. The access Techo is holding on techo-relay is root-level, not a peer account, so stopping him needs the vertical kind, and that is the exact climb we are about to repeat.

At the top of that ladder sits root, the all-powerful Linux account. Root carries user ID 0 (UID 0), and it can read, write, or run anything on the machine with no restrictions. Getting a shell as root is the whole game.

The SUID Mechanism<br>
Most root compromises are not movie wizardry. They are somebody's forgotten shortcut. To see how one such shortcut works, consider a normal, necessary Linux feature: the SUID bit.

Normally, a program runs with the privileges of the person who launched it. The SUID (set user ID) bit changes that. When it is set on a program, the program runs with the privileges of the file's owner instead. You can spot it in a file listing:

<img width="484" height="75" alt="image" src="https://github.com/user-attachments/assets/dc23d429-da6c-4d4f-9610-03ea607d7759" />

Look at the s where you would normally expect an x. That single letter means SUID is set. Because /usr/bin/passwd is owned by root, any user who runs it briefly gains root's power, just long enough to update their password file. This is deliberate and safe here. It becomes dangerous when a program with the SUID bit can be tricked into running arbitrary commands, because then anyone who runs it becomes root.

Try It Yourself: Look again at the permission string -rwsr-xr-x. A lowercase s means the SUID bit is set and the file is executable. What would a capital S in that same position tell you about whether the program can actually run?

When Trusted Tools Become the Way In<br>
PwnKit is one named example. Another is Baron Samedit (CVE-2021-3156), disclosed in 2021. It abused the very command people trust to safely run things as an administrator: sudo. A flaw in how sudo parsed its arguments let almost any local user, even accounts with no special rights at all, become root without a password. Like PwnKit, it had been hiding for years inside a default, trusted component.

Notice the pattern across both. The route to root was not an exotic kernel exploit. It was a trusted, everyday tool with a hidden flaw. Attackers rarely break down walls; they find the door someone left unlocked. That is exactly the mindset we carry into Techo's box.

Because here is the thing about that relay box. It is running a specific, recent, critically flawed version of sudo, the same trusted tool Baron Samedit abused. In the next task, we get on the box and find it.

Finding the Weakness

Techo's relay box runs sudo, the same trusted tool Baron Samedit abused back in Task 2. That alone is unremarkable; almost every Linux distribution ships sudo. The problem is the specific build. This box ships a version carrying a flaw disclosed in 2025. It is scored a critical 9.3 out of 10 by the CVE assigner, though NVD's own analysts rate it 7.8 (High) because they judge that an attacker needs a local account first, which is exactly the position you are in. Before McSkidy can climb, we need to get on the box, confirm exactly which sudo is installed, and understand precisely why that one version number hands out root. So this task is about looking before leaping.

Enumeration First, Exploitation Second<br>
McSkidy already holds a foothold, and Task 2 laid out exactly why that is not the same as owning the box. The temptation for a beginner is to start firing exploits immediately. Experienced attackers do the opposite. They enumerate first, meaning they gather facts about the machine before touching anything. You cannot pick the right key until you know the shape of the lock.

The first question any attacker asks is "who am I right now?" The id command answers it.

<img width="610" height="77" alt="image" src="https://github.com/user-attachments/assets/c29b52f2-2e75-4cb2-9497-82b5b5c31756" />

We are user ID 1001, an ordinary account. No special groups, and critically, no sudo group membership. Keep that fact in mind; it becomes the punchline shortly.

Reading the Sudo Version<br>
Now for the fact this whole room turns on. The version number of sudo.

<img width="226" height="122" alt="image" src="https://github.com/user-attachments/assets/d94a566f-34fc-4c52-b1f9-5a5a98c9580b" />

The first line is the one that matters. 1.9.15p5 sits inside the vulnerable range for CVE-2025-32463, the flaw that affects sudo releases 1.9.14 through 1.9.17. A single number is the difference between a hardened box and a wide-open one.

Let's also check what commands this account is allowed to run as root.

<img width="490" height="153" alt="image" src="https://github.com/user-attachments/assets/6551853b-411b-4a82-9377-eb38537bbc8f" />

Read that carefully. bandit-hunter is not permitted to run anything through sudo. On an ordinary box, this line means the account is a dead end for sudo abuse. Here, it does not, and understanding why is the heart of the vulnerability.

Why CVE-2025-32463 Hands Out Root<br>
Picture sudo as a security guard checking ID at a restricted door. This particular guard has a bad habit: he starts reading your paperwork while you are still walking through the doorway, before he has actually confirmed you are allowed in. Hand him a stack of paperwork you wrote yourself, with an instruction buried inside that reads "give this person the master key," and because he is still holding that key while he reads, he follows the instruction before he ever reaches the part where he should have turned you away. That ordering mistake, checking too late, is exactly what CVE-2025-32463 abuses. Let's see precisely which piece of sudo's paperwork gets read too early.

Here is something worth noticing: sudo is itself a SUID-root binary. It is owned by root and carries the set user ID bit, which is exactly why a flaw in sudo's own logic can hand out root access. The bug is in sudo's own decision-making, not in a file left lying around.

The abused option is --chroot, short form -R. Normally --chroot tells sudo to treat a named directory as the fake root of the filesystem. The flaw is one of ordering: sudo resolves paths inside that user-controlled fake root before it checks the sudoers policy that should authorize the request.

That ordering mistake is everything. An attacker builds a fake root directory, then plants a malicious nsswitch.conf inside it. That file normally lives in /etc and tells the system where to look up users, groups, and hosts. The rogue copy points those lookups at an attacker-supplied shared object. When sudo resolves paths against the fake root, it loads that library as root and runs the attacker's code. No sudoers entry required, which is why the sudo -l refusal above is irrelevant.

The Fix and the Defense<br>
The sudo maintainers patched this in release 1.9.17p1. Upgrading past the vulnerable range closes the flaw outright. Alongside patching, least privilege is the standing defense: keep accounts and options trimmed to only what is genuinely needed, so a single logic bug has less to grab.

Try It Yourself: Before moving on, run sudo --help and look for the -R option in the output. Which long-form option name does it map to, and does that match the option CVE-2025-32463 abuses?

Let's step back and look at what we just did. We logged in, asked who we were, read the version, and checked our permissions, all before considering any exploit. That order is the transferable pattern: enumeration narrows an infinite space of "what could I try" down to a single confirmed weakness. We now know the box runs vulnerable sudo 1.9.15p5, we know the --chroot option is the door, and we know exactly how the malicious nsswitch.conf turns that door into a root shell.

The Climb<br>
Everything is in place. We have the foothold, logged in as bandit-hunter on Techo's relay box. We confirmed in the previous task that it runs sudo 1.9.15p5, squarely inside the vulnerable range for CVE-2025-32463. We understand the trick: the --chroot option resolves paths inside a fake root we control, so sudo can be steered into loading a library we wrote as root, even though bandit-hunter is not in the sudoers file. All that theory has been building to one moment. It is time to run the climb and watch the prompt change.

Meet the Exploit<br>
Rather than type a dozen fragile commands by hand, Echo left two files in the home directory: library.c, the source for a rogue shared object, and exploit.sh, the driver script that builds the trap and pulls the trigger. Let's look at what each part does before we run it.

Note that you can check the contents of these two files by using an editor such as nano; for example nano library.c and nano exploit.sh. You can exit nano by pressing CTRL-X (the buttons CTRL and X combined).

library.c is short on purpose. Its only job is one function marked as a constructor, meaning it runs automatically the instant the library is loaded, before any other code gets a chance to run. That function calls setreuid(0,0) and setregid(0,0) to become root, then launches /bin/bash.

exploit.sh stages the trap around it. First, it creates a scratch directory and builds a fake root inside it, copying /etc/group in so group lookups keep resolving normally. Second, it plants a malicious nsswitch.conf in that fake root that tells the system to look up passwords from a directory we own. Third, it compiles library.c into a rogue shared object named to match that lookup. Fourth, it fires the trigger: sudo -R woot woot, pointing sudo's chroot resolution at our fake root so it loads that rogue library, and its constructor runs, with root's privileges.

In technical terms, the script turns the path-resolution-before-policy-check flaw from Task 3 into a working exploit: sudo reads our config, loads our code, and never once checks whether bandit-hunter was allowed to run anything.

Running the Exploit<br>
Make sure you are still connected over SSH as bandit-hunter. From the home directory, run the script.

<img width="357" height="99" alt="image" src="https://github.com/user-attachments/assets/7151d7a3-4d91-4f9b-91d4-3ea2995afc2a" />

Watch the prompt. It changed. The $ that marks an ordinary user became a #, and the username in front of it is now root. That single character is the whole point of privilege escalation. We walked onto this box as a low-privilege user, and now we are standing at a root shell.

Confirming Root and Capturing the Flag<br>
Never trust a changed prompt alone; confirm it. Run the same enumeration command we used in Task 3, and compare the output.

<img width="476" height="66" alt="image" src="https://github.com/user-attachments/assets/a958fa65-616d-4749-86b5-2335a423fe22" />

In Task 3, id returned uid=1001(bandit-hunter). Now it reads uid=0(root), with bandit-hunter's old group trailing along as a supplementary group. UID 0 is the all-powerful account we defined in Task 2, and we are it. That means we can read files that were locked to root, including the one Techo hid.

<img width="331" height="41" alt="image" src="https://github.com/user-attachments/assets/f973752b-774c-44c8-9de3-f61dcec7ab28" />

That flag is the proof McSkidy and Echo needed. Root on Techo's relay box means full control: the grid override Techo planted here is theirs to reverse, and they can read what he staged, trace where he went next, and stay, at last, one step ahead.

