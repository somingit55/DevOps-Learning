#### Docker Architecture

Docker Architecture ek Client-Server Architecture hai, jisme Docker Client, Docker Daemon, Docker Images, Containers aur Docker Registry milkar kaam karte hain.

Docker Architecture ke 3 main parts hote hain:
1. Docker Client
2. Docker Host
3. Docker Registry

1- Docker Client ek interface hai jiske through user Docker ko commands deta hai.

docker run nginx
Is command ko Docker Client receive karta hai aur Docker Daemon ko Docker API ke through request bhejta hai.

Docker Client ke examples:
- Docker CLI (Command Line Interface)
- Docker Desktop GUI
- Docker API clients

Simple language: Docker Client user aur Docker Engine ke beech communication karwata hai.

3. Docker Host kya hota hai?
Docker Host woh machine ya environment hai jahan Docker Engine containers run karta hai.

Ye ho sakta hai:
- Linux Server
- Windows/Mac par Docker Desktop ka Linux environment
- Cloud Virtual Machine
Docker Host ke andar images, containers, volumes aur networks manage hote hain.

Docker Host woh machine ya environment hai jahan Docker Engine containers run karta hai.

Ye ho sakta hai:
- Linux Server
- Windows/Mac par Docker Desktop ka Linux environment
- Cloud Virtual Machine
Docker Host ke andar images, containers, volumes aur networks manage hote hain.

4. Docker Daemon kya hota hai?

Docker Daemon ko dockerd bhi kehte hain.

Ye Docker architecture ka bahut important component hai.

Iske main tasks:
1. Images manage karna.
2. Containers create karna.
3. Containers start aur stop karna.
4. Networks manage karna.
5. Volumes manage karna.
6. Docker API requests handle karna.

docker run nginx
Jab tum command dete ho, Docker Daemon request process karta hai aur required container create aur start karwata hai.
Yaad rakho: Docker Client command deta hai, Docker Daemon us command ko execute karwane ka kaam karta hai.

5. Docker Engine kya hota hai?
Docker Engine Docker ka core software hai jo containers build aur run karne ke liye use hota hai.

Iske main parts hain:
- Docker API
- Docker Daemon (dockerd)
- Container runtime components
Docker Engine ke through hi hum Docker images aur containers manage karte hain.

Docker Architecture mein Linux Kernel ka role
Ye thoda advanced but important concept hai.

Docker containers Linux kernel ki kuch important technologies use karte hain:

1. Namespaces

Namespaces containers ko isolated environment provide karte hain.

Example:
- PID Namespace – Process isolation
- Network Namespace – Network isolation
- Mount Namespace – Filesystem mount isolation
- UTS Namespace – Hostname isolation
- IPC Namespace – Inter-process communication isolation
- User Namespace – User/group ID isolation
2. cgroups (Control Groups)

cgroups containers ke resource usage ko control karte hain.

Example:
- CPU limit
- Memory limit
- Process resource management
3. Union Filesystem

Layered filesystem provide karta hai, jisse Docker images ki layers efficiently store aur reuse ho sakti hain.

**Maan lo tum ek Nginx Web Server run karna chahte ho.**
Ye complete process hai:
1. Tum Docker Client mein command likhte ho.
2. Client Docker Daemon ko request bhejta hai.
3. Daemon check karta hai ki Nginx image available hai ya nahi.
4. Image available nahi hai toh Registry se pull hoti hai.
5. Daemon containerd ke through container creation process coordinate karta hai.
6. runc container environment create karta hai.
7. Nginx Container run ho jata hai.

**Step 1: User command deta hai** **docker run -d -p 8080:80 nginx**
- Step 2: Docker Client
- Docker CLI command ko Docker Daemon tak pahunchata hai.
- Step 3: Docker Daemon
- Daemon check karta hai ki Nginx image local machine par available hai ya nahi.
- Step 4: Docker Registry
- Agar image available nahi hai, toh Docker Hub se image pull karta hai.
- Step 5: Docker Image
- Image local machine par download ho jaati hai.
- Step 6: containerd and runc
- Container create aur start karne ki process coordinate hoti hai. runc container environment set up karta hai.
- Step 7: Docker Container
- Nginx container run ho jata hai.
- Step 8: Browser
