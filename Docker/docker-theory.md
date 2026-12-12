#### Docker Architecture – Interview Definitions

#### Docker Client (CLI)

- Docker Client is a command-line interface that allows users to interact with Docker by executing commands. It communicates with the Docker Daemon through the Docker API.

#### Docker Daemon (dockerd)

- Docker Daemon is a background service responsible for managing Docker objects such as images, containers, networks, and volumes. It receives requests from the Docker Client and performs the required operations.

#### Docker Engine

- Docker Engine is a containerization platform used to build, run, and manage Docker containers. It includes the Docker Daemon, Docker API, and container runtime integration.

#### Docker Image

- A Docker Image is a read-only template that contains application code, dependencies, libraries, and configuration required to create and run a container.

#### Docker Container

- A Docker Container is a lightweight, isolated environment created from a Docker Image. It provides everything needed to run an application consistently across different environments.

#### Docker Registry / Docker Hub

- Docker Registry is a storage and distribution system used to store and share Docker Images. Docker Hub is a popular public registry where developers can upload and download Docker Images.

#### Dockerfile

- A Dockerfile is a text file that contains a set of instructions used to build a Docker Image. It defines the base image, application dependencies, files, and commands required to create the image.

#### Docker Volumes

- Docker Volumes are used to store and persist application data outside the container's writable layer. They help preserve data even when a container is deleted or recreated.

#### Docker Networking

Docker Networking allows containers to communicate with each other and with external networks. It provides different network drivers, such as Bridge, Host, None, and Overlay.

#### Container Runtime (containerd and runc)

- A Container Runtime is responsible for creating and running containers. containerd manages the container lifecycle, while runc is a low-level runtime that creates and runs containers according to OCI specifications.

#### Dockerfile
- A Dockerfile is a text file that contains instructions to build a Docker image, such as the base image, dependencies, application code, and configuration.

#### Docker Image
- A Docker Image is a read-only template that contains application code, libraries, dependencies, and configuration required to create a container.

#### Docker Container
- A Docker Container is a running instance of a Docker image that provides an isolated environment to execute an application.

#### Docker Hub
- Docker Hub is a cloud-based container registry service provided by Docker that allows users to store, share, and download Docker images.

#### PAT (Personal Access Token): 
- A Personal Access Token is a secure authentication token used instead of a password to access services like Docker Hub, allowing users to authenticate and perform authorized operations.