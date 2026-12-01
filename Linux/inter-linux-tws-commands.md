#### Links
- Links are shortcuts
- Links are used to access a file through another name or path.
- **Hard Link:** A hard link is another name for the same file and shares the same inode.
- **Soft Link** (Symbolic Link): A soft link is a shortcut that points to the path of the original file.
- **ln** = Hard Link
- **ln -s** = Soft Link
- **-l** = Long listing format.
- **-i** = Inode number dikhata hai.

#### hardlink
- Cretae a file name as **original.txt**
- Create a hardlink for above file **ln original.txt hardlink.txt**
- You can check using **cat filename** for both and output will same.
- Check file using this command **ls -li original.txt hardlink.txt**

**Output on terminal:**

301587 -rw-rw-r-- 2 ubuntu ubuntu 12 Nov 29 07:50 hardlink.txt
301587 -rw-rw-r-- 2 ubuntu ubuntu 12 Nov 29 07:50 original.txt

original.txt inode = 1001
hardlink.txt inode = 1001

#### softlink 
- File as already created name as **original.txt**
- Create a softlink for above file **ln -s original.txt softlink.txt**
- softlink.txt ek shortcut hai jo original.txt ko point karta hai.
- If you delete original.txt the then **cat softlink.txt** will through
  the error **cat: softlink.txt: No such file or directory**
- If you change in original.text file then changes will appear in softlink also.

#### cut 
- **cut** is used to extract specific columns or fields from a file.
- Ex- **cut -c 1-5 notes.txt**
- You can use **-b, -c** 
- -b = Bytes, -c = Characters.

#### tee 
- tee is used to display output and save it to a file at the same time.
- Ex- **ls | tee output.txt**

#### sort 
- sort is used to sort lines of text alphabetically or numerically.
- **Ex- sort fruits.txt**

#### sort -n numbers.txt
- sort -n is used to sort lines of numerically.
- Ex- **sort -n numbers.txt**

#### diff
- diff is used to compare two files and show the differences between them.
- Ex- **diff file1.txt file2.txt**

**File Editing Commands**

## nano
- Nano is a simple text editor used to create and edit files in Linux.
- Ex- **nano notes.txt**
**In nano editor:**
- Write Text
- Save: Ctrl + O, Enter
- Exit: Ctrl + X
- Search: Ctrl + W

## vi
- Vi is a command-line text editor used to create and edit files in Linux.
- Ex- **vi notes.txt**
**In vi editor:**
- Insert mode: i
- Save and exit: Esc phir :wq phir Enter
- Exit without saving: Esc phir :q! phir Enter
- Save only: Esc phir :w phir Enter

**Login related commands**

#### SSH (Secure Shell)
- SSH is a network protocol used to securely connect to and access a remote computer or server.
- **SSH Commands**
- ssh username@IP_address ---  ssh ubuntu@192.168.1.10

- ssh = Secure Shell
- ubuntu = Server ka username
- 192.168.1.10 = Server ka IP address

**How to SSH in AWS EC2**

- if you have .pem key
- ssh -i mykey.pem ubuntu@YOUR_PUBLIC_IP
- ssh -i devops.pem ubuntu@13.234.XX.XX

**SSH important commands**
- Command	Use
- ssh user@ip	Remote server connect
- ssh -i key.pem user@ip	Private key se connect
- exit	SSH connection close
- whoami	Current username check
- hostname	Server name check

**SSH Client**
SSH Client ek software hota hai jo SSH protocol ka use karke remote server se connection banata hai.

Examples:
- PuTTY
- OpenSSH Client
- MobaXterm

Actual connection flow
1. PuTTY se request bheji
   
   Tumhare laptop se EC2 ke Public IP par request gayi.
2. EC2 ke Port 22 par pahunchi
   
   Port 22 SSH connection ka destination port hai.
3. Security Group check hua
   
   AWS check karta hai ki tumhare IP se Port 22 par connection allowed hai ya nahi.
4. SSH service request receive karti hai
   
   EC2 ke andar sshd service SSH connection handle karti hai.
5. SSH authentication hota hai
   
   Private key ke through verify hota hai ki tum authorized ho ya nahi.
6. Secure connection establish hota hai
   
   SSH encrypted communication channel banata hai.
7. Terminal access milta hai
   
   Ab tum EC2 ke Linux terminal mein commands chala sakte ho.

Ek line mein poora concept:
Public IP → Port 22 → Security Group → SSH Service → Authentication → Encrypted Connection → Terminal Access.