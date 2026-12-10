#### Why Do We Need Docker?

- We need Docker to package applications with all their dependencies into containers so they can run consistently across different environments without compatibility issues.

- **In simple words:** Docker solves the "It works on my machine" problem by ensuring applications run the same way on development, testing, and production environments.

#### Where Did Docker Come From?

- Docker was initially developed by Solomon Hykes as an internal project at dotCloud, a cloud hosting company. It was publicly released as an open-source project in March 2013.

#### What is Docker?

- Docker is an open-source platform used to build, package, and run applications inside lightweight containers with all their dependencies.

#### Why is Docker Used?
- Docker is used to make applications portable, consistent, and easy to deploy across different environments without compatibility issues.


#### Docker Use Cases

- Docker is used for microservices, application deployment, CI/CD pipelines, testing, development environments, and cloud-based applications.

#### Docker Features

- **Portability:** Run applications on different environments.
- **Lightweight:** Uses fewer resources than virtual machines.
- **Isolation:** Keeps applications and their dependencies separate.
- **Scalability:** Easily create and manage multiple containers.
- **Fast Deployment:** Start and deploy applications quickly.

#### Docker Architecture

- Docker Architecture is a client-server architecture that allows users to build, run, manage, and distribute containers using components like Docker Client, Docker Daemon, Docker Host, and Docker Registry.

-  Docker Architecture has 3 main parts:

1. Docker Client
2. Docker Host
3. Docker Registry

1. The **Docker Client** is a command-line interface (CLI) that allows users to interact with Docker by sending commands to the Docker Daemon.

**Docker Client Examples:**
- Docker CLI (Command Line Interface)
- Docker Desktop GUI
- Docker API clients

2. The **Docker Host** is the machine where Docker runs and manages containers, images, networks, and volumes through the Docker Daemon.

**Docker Host Examples**

- Linux Server
- Windows/Mac par Docker Desktop ka Linux environment
- Cloud Virtual Machine

- **Docker Engine** is a containerization platform used to build, run, and manage Docker containers.

**Docker Engine has some main components:**

- Docker API
- Docker Daemon (dockerd)
- Container runtime components

- **Docker API** provides an interface that allows Docker clients and other applications to communicate with the Docker Daemon to perform Docker operations.
- **Docker Daemon(dockerd)** is a background service responsible for managing Docker images, containers, networks, and volumes.
- **containerd** is a container runtime responsible for managing the container lifecycle, including creating, starting, stopping, and deleting containers.
- **runc** is a low-level container runtime responsible for creating and running containers according to OCI (Open Container Initiative) standards.
- The **Linux Kernel** is the core component of the Linux operating system that provides essential features like process management, memory management, namespaces, and cgroups, which Docker uses to run isolated containers.

3. Docker Registry: A Docker Registry is a storage and distribution system used to store, manage, and share Docker images.

#### Virtualization
- Virtualization is a technology that allows us to create multiple virtual machines on a single physical machine, where each VM runs its own operating system using a hypervisor.

#### Containerization
- Containerization is a technology that allows us to package applications with their dependencies into lightweight, isolated containers that share the host operating system kernel.

##### Difference Between Virtualization and Containerization

**Virtualization**	                        **Containerization**
Runs multiple Virtual Machines (VMs).	Runs multiple Containers.
Each VM has its own operating system.	Containers share the host OS kernel.
Uses a Hypervisor.	                    Uses a Container Runtime.
Requires more resources.	            Requires fewer resources.
Takes more time to start.	            Starts quickly.
Provides hardware-level virtualization.	Provides OS-level virtualization.
Example: VMware, VirtualBox.	        Example: Docker, Podman.
