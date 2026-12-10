#### Docker Error's

#### SOP: Resolving Docker Permission Denied Error in Ubuntu

1. **Objective**
- To resolve the Docker permission denied error when executing Docker commands such as docker ps on an Ubuntu server.

2. **Error Description**
- When running: **docker ps**
- permission denied while trying to connect to the Docker API at unix:///var/run/docker.sock

3. **Root Cause**
- The current Ubuntu user does not have sufficient permissions to access the Docker daemon through the Docker socket (/var/run/docker.sock).

4. **Resolution Steps**
- Step 1: Verify Docker Status  **sudo systemctl status docker** *Ensure that the Docker service is running.*
- Step 2: Run Docker Command Using Sudo **sudo docker ps** *If this command works, it confirms that the issue is related to user permissions.*
- Step 3: Add Ubuntu User to Docker Group **sudo usermod -aG docker ubuntu($USER)** *This adds the Ubuntu user to the Docker group.*
- Step 4: Apply Group Changes **newgrp docker** *Alternatively, log out and log back into the server.*
- Step 5: Run command & check **docker ps**

5. **Expected Result**
- Docker commands should execute successfully.
- The permission denied error should be resolved.
- The Ubuntu user should be able to access the Docker daemon without sudo.

6. **Important Note**
- Adding a user to the Docker group grants privileges equivalent to root-level access. Only trusted users should be added to this group.

7. **Conclusion**
- The Docker permission issue is resolved by adding the Ubuntu user to the Docker group and applying the updated group permissions.