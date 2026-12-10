#### How to install Docker ?

#### sudo apt-get update
- Refresh the package list only not update the system software.

#### sudo apt-get upgrade -y
- Now you can installed and upgrade packages

#### sudo apt-get install docker.io
- Installing docker and their components.

#### sudo systemctl status docker
- Check the docker service is running or not.

#### When you typed first time **docker ps**
- **It will throw the error:** permission denied while trying to connect to the Docker API at unix:///var/run/docker.sock
- The current Ubuntu user does not have sufficient permissions to access the Docker daemon through the Docker socket (/var/run/docker.sock).

#### sudo usermod -aG docker $USER

- **sudo** Executes the command with administrator privileges.
- **usermod** Modifies an existing Linux user's account settings.
- **-a** Appends the user to an additional group without removing existing group memberships.
- **G** Specifies the supplementary group(s) to add the user to.
- **docker** The name of the Docker group.
- **$USER** Represents the currently logged-in user's username.(Ubuntu,Linux).

#### newgrp docker
- **newgrp** Starts a new shell with a different active group.
- **docker** Specifies the Docker group. 