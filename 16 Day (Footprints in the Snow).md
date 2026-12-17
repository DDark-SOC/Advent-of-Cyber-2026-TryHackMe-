Starting from the Basics

Before investigating the attack, we first need to understand the service the attackers targeted. The server McSkidy discovered was not accessed directly. Instead, the GET Bandits attempted to connect remotely using SSH.

SSH is a protocol that allows users to securely connect to another computer over a network. System administrators use SSH every day to manage servers, update software, transfer files, and troubleshoot machines without physically being in front of them.

When someone connects through SSH, the server asks for proof of identity. This process is called authentication. The user provides credentials, usually a username and password, and the SSH server checks whether they are correct. If the credentials match, access is granted. If they do not, the login attempt is rejected.

How SSH Authentication Works<br>
Imagine a locked door protecting a server. The username is the name written on the keycard, and the password is the secret code needed to open the lock. SSH checks both pieces of information before allowing entry.

The authentication process looks like this:

<img width="555" height="364" alt="image" src="https://github.com/user-attachments/assets/ebb62954-3396-4353-814d-fa9f43eab1bb" />

On Linux systems, the most common way to connect to an SSH server is with the ssh command. The basic format is:

<img width="784" height="208" alt="image" src="https://github.com/user-attachments/assets/7ccddc72-7635-491c-8a53-da620c5ad180" />

The command tells the SSH client which account to use and which server to contact. The server then asks for the password before deciding whether to allow access

Password Authentication vs Key Authentication<br>
SSH can use different methods to verify users. The two most common are password authentication and SSH key authentication.

Password authentication relies on a secret phrase that the user remembers. This is convenient, but it creates a problem: passwords can be guessed. Weak, reused, or common passwords give attackers a chance to break into accounts through repeated attempts.

SSH key authentication works differently. Instead of typing a password, the user proves their identity using a pair of cryptographic keys: a private key kept secret by the user and a public key stored on the server. Because the private key cannot realistically be guessed, this method is much harder to attack.

When using SSH keys, the login process changes slightly. The SSH client uses the private key stored on the user's machine, and the server checks whether it has the matching public key configured for that account. If the key pair is valid, access is granted without asking for a password.

<img width="728" height="182" alt="image" src="https://github.com/user-attachments/assets/e91c3d15-4c83-4fcf-8e3a-4281eb492a75" />

The -i option tells the SSH client which private key file to use. In this example, id_rsa.pem is the private key that proves the user's identity. If the server has the matching public key configured, the user is logged in successfully.

The main difference is that password authentication requires the user to prove they know a secret, while key authentication requires the user to prove they possess the correct private key.

<img width="748" height="171" alt="image" src="https://github.com/user-attachments/assets/1e13b2da-7e4e-4563-96b1-71787366cc70" />

Why Attackers Target SSH<br>
SSH is valuable to attackers because a successful login gives them a real account on the system. Unlike some attacks that only exploit a single application, an SSH compromise can provide a remote command line where attackers can explore files, steal information, install tools, and move deeper into a network.

Threat Actors Side<br>
McSkidy now understands what the GET Bandits targeted, but one question remains: how did they get past the login screen? The attackers did not exploit a flaw in the server itself. Instead, they relied on a much simpler idea: keep trying passwords until one works.

This technique is called a brute-force attack. It is a method where an attacker attempts many possible passwords or keys until they discover the correct one. The attacker does not need to know the password beforehand; they simply rely on repeated guesses and automation to increase their chances of success.

Although the idea is simple, it can become extremely effective when users choose weak passwords. A password such as password123 or welcome1 may only take seconds to discover with automated tools.

How SSH Brute-Force Attacks Work<br>
During an SSH brute-force attack, the attacker needs three main pieces of information:
- The target server: The IP address or hostname running the SSH service
- The username: The account they want to access
- A list of possible passwords: A collection of common or stolen passwords to test

The attack follows a simple process:

<img width="555" height="290" alt="image" src="https://github.com/user-attachments/assets/6fe1e0a1-9f92-45cf-92fd-7683aa4452d2" />

Manual Password Guessing<br>
An attacker could attempt logins manually using the ssh command. However, this method is slow and unrealistic when hundreds or thousands of passwords need to be tested.

<img width="677" height="167" alt="image" src="https://github.com/user-attachments/assets/8e703d0a-2486-4b46-92c9-92d392dce471" />

Repeating this process by hand would take far too long. This is why attackers use automated tools that can send many login attempts without manually typing every password.

Automating the Attack with Hydra<br>
One of the most common tools used for password brute-force testing is hydra. Hydra is a fast login cracker that supports many network services, including SSH, FTP, HTTP, and more.

Security professionals also use tools like Hydra during authorised penetration tests to identify weak passwords before attackers find them.

The basic syntax for testing SSH credentials with Hydra is:

<img width="630" height="83" alt="image" src="https://github.com/user-attachments/assets/386667a4-f745-4564-bd92-cd12fe26dc4a" />

Each option has a specific purpose:

<img width="430" height="306" alt="image" src="https://github.com/user-attachments/assets/63e8f431-c414-479a-b938-b8678b72030f" />

Walking Through an Example<br>
Imagine an attacker has discovered an SSH server and believes the username is it-backup. They also have a small password list containing common passwords.

<img width="1072" height="296" alt="image" src="https://github.com/user-attachments/assets/0a6df286-93a7-485e-9c4a-9900575aecfc" />

The important line is the one reporting a valid login:

<img width="368" height="45" alt="image" src="https://github.com/user-attachments/assets/4a9e8f27-76a6-4225-b091-461ef93f03e9" />

The attacker now has working credentials and can use them to connect through SSH. This is why weak passwords are dangerous: the SSH service itself was secure, but the password protecting the account was easy to guess.

Why Brute-Force Attacks Succeed<br>
A brute-force attack does not rely on breaking encryption or bypassing SSH security. It succeeds when the account protection is weak enough for repeated guesses to eventually reveal the correct password.

The success of this attack depends on several factors:
- Password strength: Short and common passwords are much easier to guess
- Password reuse: A leaked password from another service may also work on SSH
- Available information: Knowing usernames or organisation details helps attackers narrow their guesses
- Automation: Tools like Hydra can perform thousands of login attempts much faster than a human

Ready to Detect<br>
The GET Bandits may have tried to hide their activity, but every action they performed left traces behind. When someone attempts to connect to a Linux server through SSH, the system records important details about the login attempt.

These records are called authentication logs. They contain information about successful logins, failed password attempts, invalid usernames, and other events related to user authentication.

For defenders, these logs are like a security camera. They do not stop an attacker, but they provide evidence of what happened and can reveal suspicious behaviour.

Understanding SSH Authentication Logs<br>
On many Linux systems, SSH authentication events are stored in the /var/log/auth.log file. Administrators and security analysts regularly review this file when investigating suspicious login activity.

<img width="998" height="205" alt="image" src="https://github.com/user-attachments/assets/73db67f9-f614-494c-8620-612d4306b0ed" />

Each line provides information about what happened during the login attempt. The most important parts are:

<img width="587" height="233" alt="image" src="https://github.com/user-attachments/assets/fbd9ec18-00ac-4ac2-ad34-54d90879aa6c" />

Spotting Brute-Force Behaviour<br>
A single failed login is not unusual. Users forget passwords, mistype usernames, or accidentally enter incorrect credentials. The warning sign is when hundreds of failed attempts appear close together.

During a brute-force attack, defenders usually notice patterns such as:
- The same IP address making many login attempts
- Repeated attempts against the same username
- Attempts against many different usernames
- A successful login after many failures

For example, these entries show a clear attack pattern:

<img width="698" height="177" alt="image" src="https://github.com/user-attachments/assets/67210243-8d38-41b4-aed4-3c9fccabaf04" />

The important clue is the repeated attempts coming from the same source. The final successful login suggests the attacker eventually discovered valid credentials.

Filtering Logs Efficiently<br>
Real authentication logs can contain thousands of lines. Instead of reading everything manually, investigators use command-line tools to search for useful information.

The grep command searches through text and displays only lines matching a specific keyword. For example, we can search for failed SSH attempts:

<img width="651" height="156" alt="image" src="https://github.com/user-attachments/assets/b977ece1-02b7-4aa4-b8cc-eedc7c48ddd2" />

We can also search for successful logins:

<img width="657" height="129" alt="image" src="https://github.com/user-attachments/assets/029fd700-756e-43d1-8ab4-1a085020b467" />

Combining failed and successful login information helps investigators understand the complete story: who tried to access the system, how many attempts were made, and whether the attacker eventually succeeded. It is important to understand that this type of investigation is effective when password-based authentication is used. It may not provide the same visibility in cases where authentication is performed using keys instead of passwords.

<img width="599" height="293" alt="image" src="https://github.com/user-attachments/assets/9fb55e16-03b0-446c-ae7e-a8d617178f50" />

<img width="1097" height="372" alt="image" src="https://github.com/user-attachments/assets/384060c2-4e98-46fd-808d-c49263700ae1" />

<img width="647" height="144" alt="image" src="https://github.com/user-attachments/assets/9f30d3bc-3a91-4485-8398-2a095dea47a0" />

grep -E "Failed password" /var/log/auth.log.1

<img width="1103" height="177" alt="image" src="https://github.com/user-attachments/assets/ca8334cb-e3ef-46b3-b0db-c29dad28cbbd" />

<img width="406" height="146" alt="image" src="https://github.com/user-attachments/assets/2e688593-752e-4f78-9321-8a08fecfb15a" />

<img width="1109" height="109" alt="image" src="https://github.com/user-attachments/assets/3d6754a4-c744-4f89-a831-ed090fba961d" />

<img width="669" height="123" alt="image" src="https://github.com/user-attachments/assets/adc704d9-b0fd-4414-81fd-c5048a71f91d" />

<img width="1129" height="63" alt="image" src="https://github.com/user-attachments/assets/790eed34-f220-4d82-84f9-a7b554a391c8" />
