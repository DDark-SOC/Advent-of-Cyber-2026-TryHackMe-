A Knock Before Christmas

Port scanning is the art of finding out which doors on a target machine are open and what's listening behind them. Think of it as an apartment building. You can knock on each door and, if you get an answer, it means someone is home, i.e. the port is open.

Nmap (Network Mapper) is the industry-standard tool for this. It sends packets to each port and watches for responses that indicate whether a port is open, closed, or filtered.

When McSkidy cases a target, she works through the ports methodically: default scan first, then dig into what she finds. That's the workflow we'll follow here.

Step 1: The Default TCP Scan

<img width="717" height="485" alt="image" src="https://github.com/user-attachments/assets/af45bd4f-326c-4919-84b4-94ac13352cc2" />

Start with a basic nmap scan against the power grid server:

<img width="160" height="40" alt="image" src="https://github.com/user-attachments/assets/1fd2cf13-e888-4f22-b4c5-67fd775b7c85" />

By default, Nmap scans the 1000 most commonly used TCP ports. It's a sensible starting point, because most services live in well-known ranges. The output gives you a table of open ports and Nmap's best guess at the service behind each one.

<img width="699" height="446" alt="image" src="https://github.com/user-attachments/assets/27bcee5e-3027-4bec-8d9c-5440182b935b" />

You should see four open ports:

<img width="748" height="313" alt="image" src="https://github.com/user-attachments/assets/301af0c6-4a0e-4e78-9e5d-07468bacea0c" />

Four open TCP ports. The third column is Nmap's guess based on well-known port assignments. It's not always accurate, and it tells you nothing about software versions. We'll fix both of those shortly.

What about the other 64535 ports?

The default scan doesn't touch them. To cover every possible TCP port, add -p-:

<img width="190" height="34" alt="image" src="https://github.com/user-attachments/assets/9210ec1a-2e0e-4aa7-b6a9-ae1ce5e584e7" />

This takes longer but it's the only way to catch services hiding on unusual ports. For now, the full scan found what we need (notice that port 1225 appears as filtered). It exists, but it's gated behind a firewall rule. That's the control channel. We'll get to it.

<img width="691" height="348" alt="image" src="https://github.com/user-attachments/assets/80d2f8e9-25c8-4653-a373-06352506918d" />

Step 2: Reading the Power Grid Operations Dashboard (Port 80)

<img width="712" height="460" alt="image" src="https://github.com/user-attachments/assets/4633a3ae-aa6f-45f3-be66-ad1d19eba12b" />

Open a browser to http://MACHINE_IP, or use curl from the terminal:

<img width="203" height="40" alt="image" src="https://github.com/user-attachments/assets/4c48bcc3-ece1-4688-bb28-dc5b7a31e5cb" />

This is the Power Grid Operations Dashboard — the grid's own internal status page, now tampered with by the GET Bandits. Reading web interfaces is a habit worth building: services routinely expose information in their UI that helps you understand the broader system.

In this case, the Bandits left something behind. If you are using a browser, right-click the page, then View-Source.

<img width="816" height="431" alt="image" src="https://github.com/user-attachments/assets/2e8cecea-7479-4290-8987-6325cb8214b8" />

<img width="708" height="329" alt="image" src="https://github.com/user-attachments/assets/824ff038-1642-4833-b899-a6da735dcc38" />

The dashboard contains a notice that reads:

"grid relay still broadcasting on UDP 40311, kill it later"

That's the hint we need. There's a UDP service broadcasting on port 40311. We'll come back to scan it once we've finished on TCP.

Step 3: Service and Version Detection on Port 8080

<img width="712" height="408" alt="image" src="https://github.com/user-attachments/assets/17ab5395-4549-4b23-ae8d-3e39ec9ffdb0" />

Nmap's default scan tells you a port is open. It doesn't tell you what is actually running there or which version. That's where -sV comes in. It asks Nmap to probe each port more aggressively and return a real service name and version string. Using our apartment building example, when someone replies to your first knock, you can then ask them questions about who's living there.

Run a targeted version scan on port 8080:

<img width="272" height="44" alt="image" src="https://github.com/user-attachments/assets/112484a8-ccd3-4091-879a-cd92bc6d15bf" />

The -p 8080 flag limits the scan to just that port.

<img width="693" height="203" alt="image" src="https://github.com/user-attachments/assets/c8742543-de18-4534-ac4b-8076f730518a" />

The output will now show a version string:

<img width="365" height="42" alt="image" src="https://github.com/user-attachments/assets/21aacefa-910a-462c-aeec-9f02a4193e50" />

This is GridManager, the grid's own management software, still running on an old version. That version number matters. A penetration tester immediately checks known vulnerability databases: is there a CVE for GridManager 1.6.1? Spotting outdated grid software is often exactly how attackers find a weak point, and it's how defenders know what to patch first.

Step 4: Banner Grabbing Port 3000 with Netcat

<img width="727" height="407" alt="image" src="https://github.com/user-attachments/assets/42af14e5-90ea-4345-aa29-61e3dfd23106" />

Version detection with -sV works by sending standardised probes. Banner grabbing is the raw alternative: you connect directly to a port and read whatever the service sends back the moment you connect. In our apartment building, instead of someone just saying "Yes, who is this?" after you knock, they can say "This is John, who is this?".

Some services are chatty and hand over useful information immediately, including flags.

Use nc (netcat) to connect to port 3000:

<img width="187" height="47" alt="image" src="https://github.com/user-attachments/assets/086ff3c4-c98c-43a2-924a-2ffe478f14b2" />

<img width="692" height="295" alt="image" src="https://github.com/user-attachments/assets/405b3b6f-5b88-4637-bf34-1133a57c05c7" />

Techo's daemon will respond with its banner. Read it carefully, as it contains a flag in the greeting message, a piece of Techo's own comms infrastructure leaking data it shouldn't.

Press Ctrl+C to close the connection once you have the flag.

Step 5: UDP Scanning the Grid Relay Beacon (Port 40311)

<img width="707" height="427" alt="image" src="https://github.com/user-attachments/assets/74198af1-228b-4adb-9135-d0d21dc4a3df" />

Everything so far has been TCP. UDP (User Datagram Protocol) works differently: it's connectionless, so there's no handshake. When Nmap sends a UDP probe and gets no reply, it can't tell whether the port is open and silent or simply not there. So, UDP scanning is slower and the results are less definitive than TCP.

To send raw UDP probes, you'll need elevated privileges. Scan the specific port the dashboard told us about:

<img width="313" height="39" alt="image" src="https://github.com/user-attachments/assets/2fdc9212-1c5d-4c75-bca6-a87c0dfafeba" />

- U: puts nmap into UDP mode.
- V: starts service versioning.
- C: runs default scripts to aid in fingerprinting the service.

<img width="687" height="399" alt="image" src="https://github.com/user-attachments/assets/ccb659f4-f94f-4e3a-a44e-9517b4e3ee7d" />

When the Grid Relay Beacon responds, Nmap will show the port as open and include the service's response in the output. That response contains the port-knock sequence, three port numbers, in a specific order. Write them down. It also tells you what port opens if you knock correctly.

Step 6: Port Knocking to Open Port 1225

<img width="718" height="473" alt="image" src="https://github.com/user-attachments/assets/614f5b8b-8897-436d-9494-dfab875db460" />

Port knocking is a firewall technique where a specific sequence of connection attempts to closed ports triggers a firewall rule that temporarily opens a new port. The firewall daemon watches silently for the pattern. When it sees the right ports hit in the right order, it opens the gated port for your IP address only. Think about it this way: there can be an apartment where the owner won't reply to you, unless you've knocked on three (or more) other doors in correct succession.

The Grid Relay Beacon gave you the sequence: 24, 12, 2026. Knock on those ports, in exactly that order.

<img width="805" height="45" alt="image" src="https://github.com/user-attachments/assets/c6b17956-eea9-433b-a1ad-612e7ae82349" />

The && operator runs each command strictly in order — that matters, because the knock daemon expects the ports to arrive in the right sequence. If they arrive out of order, the knock fails and port 1225 stays shut.

The -Pn and -n flags matter more than they look. -Pn skips host discovery and -n skips DNS resolution, so each scan completes almost instantly rather than pausing on a slow lookup. The knock daemon expects the full sequence within a tight window. If your scans are slow, the sequence can time out before the last knock lands and the whole thing fails.

Step 7: Connecting to Port 1225 — The Way In

<img width="727" height="481" alt="image" src="https://github.com/user-attachments/assets/58d0f121-6a7d-4ad2-aef0-d76b5abd1505" />

After a successful knock, port 1225/tcp opens for your IP. Verify it:

<img width="226" height="35" alt="image" src="https://github.com/user-attachments/assets/979d78bb-56bd-4be8-a94c-80b3498578c5" />

You should see 1225/tcp open. Now connect with netcat:

<img width="691" height="378" alt="image" src="https://github.com/user-attachments/assets/76b23a83-a9ac-4e9e-9e9b-e5588c73c9a2" />

