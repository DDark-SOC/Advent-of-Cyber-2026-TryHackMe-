What is Network Traffic ?

Before we open any tool, it helps to understand what we are actually looking at. Network traffic is just computers sending each other messages, and once we can picture that clearly, everything Wireshark shows us makes sense.

Packets, the Envelopes of the Internet<br>
Every time one computer sends data to another, that data gets broken up and wrapped into small chunks called packets. Think of a packet as an envelope. It has a "from" address, a "to" address, and a small amount of content inside. A single web page might be far too big to fit in one envelope, so it gets split across dozens or hundreds of packets, each one sent separately and reassembled at the other end.

This matters for our investigation because it means an attacker cannot send a command without it showing up as one or more packets. If the GET Bandits told the Power Grid to switch off, that instruction physically had to travel across the network as a packet, and that packet is sitting in McSkidy's capture right now

IP Addresses, the "From" and "To"<br>
Every device on a network has an IP address, a set of numbers that acts like a postal address. An IP address looks something like 10.87.45.2. When a packet travels from one computer to another, it carries a source IP address (who sent it) and a destination IP address (who it was sent to).

If we know the IP address of the Power Grid's control system, and we know the GET Bandits' packets are all going to that address, we already have half our case built before we have read a single word of what they actually sent.

Protocols, the Language Being Spoken<br>
Computers do not just send raw data at each other; they agree on a shared language first, called a protocol. Below are a few common network protocols, including HTTP and TCP, which we will encounter directly in this room:

<img width="735" height="215" alt="image" src="https://github.com/user-attachments/assets/b88c58fa-ef2d-4de0-88de-79e4b1a56089" />

Every packet in a capture is tagged with the protocol it is using, and Wireshark shows us that tag directly. Once we know a packet is HTTP, we know it is almost certainly a web request or a web response, which is exactly what we expect the GET Bandits to be using against a web-based control panel.

<img width="857" height="390" alt="image" src="https://github.com/user-attachments/assets/848b2bfb-70c6-4a98-ab64-b1417a2d4fce" />

Packet Captures, the Recording<br>
A packet capture, often called a PCAP, is a file that stores every packet that crossed a network during a given window of time, in the exact order it arrived. It is the closest thing a defender has to CCTV footage for a network. Nothing is summarised or interpreted. It is a raw recording. The truth is in there somewhere, we just have to know how to read it.

This is exactly what McSkidy's SOC produced. In the moments before the blackout, it was quietly writing every packet crossing the Wareville network to a file. We do not need to guess what the GET Bandits did, we can go and read it directly.

Geting Started with Wireshark

Introduction to Wireshark<br>
Wireshark is a free tool that opens a packet capture and lays out every single packet in a list we can actually read. It looks intimidating the first time we open it - rows of numbers and unfamiliar words, but we only need a handful of ideas to get comfortable, and we will practise all of them on a small, harmless file before we go anywhere near the blackout.

Opening the Training Capture<br>
Once the desktop loads, double-click training.pcapng inside the artefacts folder. Wireshark opens and immediately shows us a busy-looking screen split into three sections.

- The packet list (top), one row per packet. This is where we will spend almost all of our time
- The packet details (bottom-left), everything Wireshark knows about whichever packet we have selected above
- The packet bytes (bottom-right), the raw data behind that packet, which we can safely ignore for this room

We do not need to understand all three panes to get value out of Wireshark. A working SOC analyst spends most of a shift living in that top pane, scrolling, filtering, and clicking, and only looks at the packet details pane in the bottom-left when a single packet needs a closer look. We will do exactly that in a moment.

Click on any single row in the packet list now, just to see what happens. The packet details pane fills up with a short stack of labelled sections, one for each layer the packet is made of. We do not need to open any of them yet, we just need to know they are there, waiting, whenever we need a closer look at one specific packet instead of the whole list.

<img width="1111" height="593" alt="image" src="https://github.com/user-attachments/assets/8a87c342-5cbb-41c5-ba18-f327fd1751fd" />

Reading the Packet List<br>
Look at the column headings across the top of the packet list:

<img width="668" height="388" alt="image" src="https://github.com/user-attachments/assets/df4f7ea0-bfeb-4688-bcd4-24e7735cd2df" />

If we wanted to know which computer a piece of traffic was sent to, the Destination column is exactly where we would look. If we wanted to know what kind of traffic we were looking at without reading a single byte of it ourselves, the Protocol column already tells us, Wireshark has done that identification work for us already.

Filtering Out the Noise<br>
A real capture can contain thousands of packets, almost all of it irrelevant to whatever we are investigating. Scrolling through all of them by hand would take forever, and most of what we would see has nothing to do with our case. This is where the display filter bar comes in, the text box sitting just above the packet list.

Click into it and type:

<img width="108" height="50" alt="image" src="https://github.com/user-attachments/assets/bdcf74fe-3157-4d95-8ec0-7f36a32afc58" />

Press Enter. The bar turns green to confirm the filter is valid, and the packet list instantly shrinks down to only the HTTP traffic, web requests and responses. Everything else, still sitting safely in the file, is just hidden from view for now. This is the first line on McSkidy's sticky note, and now we know exactly what it does.

Every protocol Wireshark recognises can be used as a filter in this same way, and later on we will build slightly more specific filters using the same bar, but the idea never changes, type something in, press Enter, and the list narrows down to match.

<img width="1109" height="595" alt="image" src="https://github.com/user-attachments/assets/0407a4b6-2b51-4b97-9ecf-a3bdd0633d26" />

Reading a Full Conversation<br>
A single packet only shows us a fragment of a conversation, since a request and its reply usually arrive as separate packets, sometimes several of them each. To read the whole exchange, request and response together, as readable text, we use Follow Stream.

With the http filter still applied, right-click any request in the list and choose Follow > HTTP Stream. A new window opens showing the entire conversation reassembled in plain text, exactly as it was sent, with no need to piece it together ourselves packet by packet.

Try it now on the first HTTP request in training.pcapng. Somewhere in the response, wrapped in a <title> tag, is the name of the page.

<img width="1112" height="597" alt="image" src="https://github.com/user-attachments/assets/9386484a-e776-4eba-8c45-810cce222b1d" />

A Header Worth Knowing<br>
Every request carries more than just an address to go to. It also carries a short line called the User-Agent, which identifies what program sent it. A normal browser sends something like this:

<img width="561" height="46" alt="image" src="https://github.com/user-attachments/assets/57c6ef00-d165-4f15-ad1a-9a75e5ad1038" />

Attackers do not always bother imitating a real browser, and sometimes they leave a distinctive one behind without meaning to. It is worth glancing at this header on any request that looks out of place, since it can be the easiest way to tell one visitor's traffic apart from everyone else's.

Reading Login Details in the Packet Details Pane<br>
Not every login sends its password as a plain form. Some send it inside a request header called Authorization. The town portal has a small staff login page behind one of these, and it is a good place to practise reading one before we meet the real thing.

Filter for requests going to /login:

<img width="259" height="38" alt="image" src="https://github.com/user-attachments/assets/7f1ae7d1-ef9f-43b9-9674-eea94a0b9b85" />

We will see two of them: one is rejected, the next gets through. Click the one that succeeded. In the packet details pane, find the line called Hypertext Transfer Protocol and click the small arrow to open it up. Inside, find a line called Authorization and open that one too.

<img width="1106" height="599" alt="image" src="https://github.com/user-attachments/assets/03e3a1dc-b0db-4415-bc19-45bb84fc3cfa" />

A line appears underneath it called Credentials. The data actually sent in that header is a jumbled-looking string. This is called base64. Base64 is not encryption; it is just a different way of writing text so it can travel safely inside things like web headers. Turning it back into normal text takes no password and no secret key, just one simple step, and Wireshark has already done that step for us the moment we expanded the Authorization line.

Practical: Catching the GET Bandits 

Investigate the Blackout<br>
We know what a packet is, we know how to filter, and we know how to follow a stream. Now it is time to point all of that at the capture from the night the lights went out and pull the GET Bandits' traffic out of the noise.

The Last Thing McSkidy's SOC Recorded<br>
This is the file McSkidy's SOC saved in the final minutes before the generator took over, the one she has not had time to open properly herself. Somewhere inside it, sitting quietly among ordinary traffic, are the exact messages the GET Bandits sent to switch off the town, and the trail that leads back to wherever they are sending their instructions from.

Same Tools, New Case<br>
Nothing about this file is different from the one we just practised on. Same three panes, same filter bar, same Follow Stream. The only thing that has changed is what is actually inside it.

Open blackout.pcapng inside the artefacts folder, and let us find out what the bandits did not think anyone would ever read.

<img width="474" height="152" alt="image" src="https://github.com/user-attachments/assets/33e5a99f-9069-4a38-b73f-f0a2446c9713" />

<img width="1091" height="466" alt="image" src="https://github.com/user-attachments/assets/d52f4b09-ff9d-4fb5-8b24-7a40eb2cc7de" />

<img width="678" height="291" alt="image" src="https://github.com/user-attachments/assets/d887581c-7e1b-4706-9686-e94b91f4901d" />

<img width="454" height="142" alt="image" src="https://github.com/user-attachments/assets/d48a0942-77c1-4109-8d54-9f01a27fc44b" />

<img width="1098" height="663" alt="image" src="https://github.com/user-attachments/assets/3a7122d7-4603-4f60-a0e1-10deb1e5d796" />

<img width="761" height="477" alt="image" src="https://github.com/user-attachments/assets/7e7656c5-a234-4de4-9612-bfcd81b83441" />

<img width="485" height="177" alt="image" src="https://github.com/user-attachments/assets/d3e0a370-2bc2-4fb6-8cd4-fdb03b1bbdb9" />

<img width="1271" height="746" alt="image" src="https://github.com/user-attachments/assets/81131e73-805b-44df-91a9-5cfaaf024bc6" />

<img width="1273" height="647" alt="image" src="https://github.com/user-attachments/assets/111f58ce-d1c2-4d45-bd87-36fe00c247eb" />

<img width="1290" height="679" alt="image" src="https://github.com/user-attachments/assets/678e845d-eb27-4f60-b043-0984ab86587e" />

<img width="708" height="273" alt="image" src="https://github.com/user-attachments/assets/98d7a424-fdbe-40f0-aa68-f3bf2759bdc4" />
