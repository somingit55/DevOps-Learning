#### Installing Jenkins on Aws Ec2 Instance

- **Installation of Java**

- Jenkins requires Java to run, yet not all Linux distributions include Java by default. Additionally, not all Java versions are compatible with Jenkins.
- There are multiple Java implementations that you can use. OpenJDK is the most popular one at the moment, we will use it in this guide.
- Update the Debian apt repositories, install OpenJDK 21, and check the installation using the following commands:

sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version

#### Long Term Support release

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins

sudo systemctl status jenkins
sudo systemctl enable jenkins
sudo systemctl start jenkins

#### After installing check by default port 8080
- Jenkins is running on **http://18.60.142.67:8080/**
- Setup username and passwords and use jenkins.