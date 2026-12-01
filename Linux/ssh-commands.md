#### End to end connection between putty to ec2 server

1. Local Machine

- Local Machine ka matlab tumhara apna computer.

Example:
- Tumhara Windows laptop.
- MacBook.
- Linux computer.
Tum isi laptop se AWS EC2 ko connect karogi.

2. Remote Server

- Remote server matlab aisa computer jo tumhari physical location se alag kisi doosri location par hai.
- Example: AWS ke data centre mein chal raha EC2 server.
- Tumhare laptop mein nahi, AWS Cloud mein run karta hai.

3. AWS

- Amazon Web Services ek cloud computing platform hai.
- AWS tumhe internet ke through servers, storage, databases aur networking services provide karta hai.

Example:
- EC2 = Virtual server
- S3 = Cloud storage
- RDS = Managed database
- VPC = Virtual network

4. EC2

- Amazon EC2 ka full form hai Elastic Compute Cloud.
- EC2 AWS par virtual machine/server provide karta hai.

EC2 ke andar tum:
- Linux install/run kar sakti ho.
- Software install kar sakti ho.
- Website host kar sakti ho.
- Commands execute kar sakti ho.

5. IP Address

- IP Address ka matlab Internet Protocol Address.
- Ye network mein kisi device ya server ko identify karne ke liye use hota hai.

Example:

- 13.234.120.50
- Ye example EC2 ka Public IP ho sakta hai.
- Public IP: Internet se server tak pahunchne ke liye use hota hai.
- Private IP: AWS ke internal network mein communication ke liye use hota hai.

6. Protocol
- Protocol ka matlab communication ke rules.
- Jaise do log ek doosre se Hindi mein baat karte hain, waise computers bhi kuch predefined rules follow karke communicate karte hain.

Examples:
- SSH = Secure remote access
- HTTP = Website communication
- HTTPS = Secure website communication
- FTP = File transfer

7. SSH

Important concept

- SSH ka full form hai Secure Shell.
- SSH ek network protocol hai jo do computers ke beech secure communication establish karta hai.

SSH ke through:
- Remote login kar sakte hain.
- Linux commands execute kar sakte hain.
- Server manage kar sakte hain.
- Data encrypted form mein exchange hota hai.

8. SSH Client
- SSH Client ek software hota hai jo SSH protocol ka use karke remote server se connection banata hai.

Examples:
- PuTTY
- OpenSSH Client
- MobaXterm

9. PuTTY

- PuTTY ek SSH Client hai.
- Ye tumhare local Windows laptop par run karta hai.
- Iska kaam EC2 server se SSH connection establish karna hai.

10. OpenSSH

- OpenSSH SSH protocol ko implement karne wale open-source tools ka collection hai.
- Mac aur Linux mein normally pehle se available hota hai.
- Windows mein bhi OpenSSH Client available hota hai.

Example command:
**ssh -i mykey.pem ubuntu@13.234.120.50**
- Yaani Mac mein Terminal se jo ssh command chalate hain, wo generally OpenSSH Client hota hai.

11. Port
- Port ek numbered communication endpoint hota hai.
- Ye batata hai ki computer ke andar network traffic kis particular service tak pahunchna chahiye.
- **Yaad rakho: Server Port 22 ke andar nahi hota. Port 22 server ke operating system mein hota hai.**

**Examples:**
- Port	Service
- 22	SSH
- 80	HTTP
- 443	HTTPS
- 21	FTP

12. SSH Server (sshd)
- EC2 Linux server ke andar ek SSH service hoti hai, jise sshd kehte hain.

Iska kaam:
- Port 22 par connection requests listen karna.
- SSH connections handle karna.
- User authentication karna.
- Secure remote login provide karna.
- PuTTY = Client
- sshd = Server-side SSH service

13. Security Group
- Security Group AWS ka virtual firewall hai.
- Ye EC2 ke incoming aur outgoing network traffic ko control karta hai.

**Example Inbound Rule:**
- Setting	Value
- Type	SSH
- Protocol	TCP
- Port	22
- Source	My IP
- Iska matlab tumhare selected IP address se Port 22 par incoming SSH traffic allow hai.

14. TCP

- TCP ka full form hai Transmission Control Protocol.
- Ye network communication ka protocol hai jo reliable data delivery provide karta hai.
- SSH normally TCP use karta hai.

EC2 ke SSH connection mein:
- Protocol = TCP
- Destination Port = 22
- TCP connection establish hone ke baad SSH communication start hoti hai.

15. Private Key aur Public Key
- SSH authentication ke liye cryptographic key pair use ho sakta hai.

Ismein do keys hoti hain:

**Private Key**
- Tumhare paas rehti hai.
- Secret hoti hai.
- Isko kisi ke saath share nahi karna.

**Public Key**
- EC2 par authorized user ke liye configured hoti hai.
- Isse server tumhari private key ke possession ko verify kar sakta hai.
AWS EC2 launch karte waqt Key Pair create kar sakti ho.

16. PEM File
- .pem ek file format hai jo private key ko store kar sakta hai.
- AWS se key pair download karne par aksar .pem file milti hai.

Example:
mykey.pem
- OpenSSH is key ko directly use kar sakta hai.

17. PPK File
- .ppk PuTTY Private Key format hai.
- PuTTY traditionally is format mein private key use karta hai.
- Isliye AWS ki .pem file ko PuTTYgen ki help se .ppk mein convert kar sakte hain.

18. Authentication
- Authentication ka matlab identity verify karna.
- SSH connection mein server check karta hai ki user ke paas valid private key hai ya nahi.
- Agar authentication successful hota hai, toh user ko login mil sakta hai.

19. Encryption
- Encryption ka matlab data ko aise format mein convert karna jise bina sahi cryptographic key ke samajhna mushkil ho.
- SSH encrypted communication provide karta hai.
- Iska matlab tumhare laptop aur EC2 ke beech bheja gaya data network par plain readable form mein nahi hota.

20. Terminal / Shell
- Terminal ek interface hai jahan tum commands type karti ho.
- Shell wo program hai jo commands ko interpret aur execute karwata hai.


Complete connection flow
1. Local Laptop
   
   Tum apna laptop open karti ho.
2. SSH Client (PuTTY / OpenSSH)
   
   SSH client open karke EC2 se connect karne ki request banati ho.
3. Public IP Address
   
   EC2 ka Public IP enter karti ho. Isse destination server identify hota hai.
4. TCP Protocol
   
   Laptop EC2 ke destination Port 22 par TCP connection establish karta hai.
5. AWS Networking
   
   VPC, subnet, route table aur Internet Gateway ke through traffic EC2 tak pahunchta hai.
6. Security Group
   
   Check hota hai ki tumhare IP se Port 22 par incoming traffic allowed hai ya nahi.
7. Network ACL
   
   Subnet level par applicable inbound/outbound rules bhi traffic ko allow ya deny kar sakte hain.
8. EC2 Operating System
   
   Request EC2 ke Linux operating system tak pahunchti hai.
9. Port 22 + SSH Service (sshd)
   
   SSH service incoming SSH connection handle karti hai.
10. SSH Handshake
    
    Encryption aur server identity verification ke steps complete hote hain.
11. Authentication
    
    Private key ke corresponding public key ke through user verify hota hai.
12. Username
    
    Ubuntu ya ec2-user jaise account se login hota hai.
13. Terminal / Shell
    
    Tum EC2 ke andar commands execute kar sakti ho.