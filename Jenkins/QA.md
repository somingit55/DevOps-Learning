#### Interview Question Answer

1. What is Jenkins?
2. Why we need Jenkins?
3. What is Job?
4. What is build?
5. What is CI-CD?
6. What is Log rotation?
7. What is Throttle builds?
8. What is concurrent builds?
9. What is Triggers?
10. What is GitHub Hook?
11. What is GITScm polling?
12. What is Poll SCM?
13. What is Build Steps?
14. What is Post-build Actions?
15. What is Environment?
16. What is Source Code Management?
17. What is Declarative Pipeline?
18. How to connect Master and Agent ?
19. What is Credential Binding?
20. What is GitHub WebHook?

#### What is Jenkins?

- Jenkins is an open-source automation server used to implement CI/CD pipelines. It automates building, testing, and deploying applications.

#### Why do we need Jenkins?

- We use Jenkins to automate repetitive software development tasks like build, testing, and deployment. It reduces manual effort, saves time, and improves software delivery.

#### What is a Job in Jenkins?

- A Job is a configured task in Jenkins that defines what actions need to be performed. For example, pulling code from GitHub and building a Docker image.

#### What is a Build in Jenkins?

- A Build is the execution of a Jenkins Job. It performs configured tasks such as code checkout, compilation, testing, and deployment.

#### What is CI/CD?

- CI means Continuous Integration, where developers frequently merge code and automated builds and tests are performed. CD means Continuous Delivery or Continuous Deployment, which automates software release and deployment.

#### What is Log Rotation?

- Log Rotation is used to manage and delete old build history and console logs in Jenkins. It helps save disk space and maintain Jenkins performance.

#### What is Throttle Builds?

- Throttle Builds is used to limit the number of builds running simultaneously for a job or group of jobs. It helps control resource utilization and prevents system overload.

#### What are Concurrent Builds?

- Concurrent Builds allow multiple builds of the same Jenkins job to run simultaneously. It saves execution time but requires sufficient system resources.

#### What are Triggers in Jenkins?

- Triggers are conditions or events that automatically start a Jenkins job. Examples include GitHub Webhook, Poll SCM, scheduled builds, and upstream jobs.

#### What is GitHub Hook?

- GitHub Hook is a mechanism that sends notifications from GitHub to Jenkins when an event occurs. It helps automatically trigger Jenkins builds when new code is pushed.

#### What is GitSCM Polling?

- GitSCM Polling is used by Jenkins to check a Git repository for new commits or code changes. When changes are detected, Jenkins can trigger a new build.

#### What is Poll SCM?

- Poll SCM periodically checks the source code repository for new changes based on a configured schedule. If changes are detected, Jenkins automatically triggers a build.

#### What are Build Steps?

- Build Steps are the tasks Jenkins executes during a job or build. Examples include running shell commands, installing dependencies, and building Docker images.

#### What are Post-build Actions?

- Post-build Actions are tasks performed after a Jenkins build finishes. Examples include sending notifications, publishing test reports, and archiving build artifacts.

#### What is Environment in Jenkins?

- Environment variables are key-value pairs used to store and access configuration information during pipeline execution. Examples include BUILD_NUMBER, JOB_NAME, and WORKSPACE.

#### What is Source Code Management (SCM)?

- SCM is used to manage and track changes in application source code using version control systems like Git and GitHub. Jenkins uses SCM to fetch source code for building and testing.

#### What is Declarative Pipeline?

- A Declarative Pipeline is a structured way to define CI/CD workflows using Jenkinsfile syntax. It uses sections like pipeline, agent, stages, and steps to automate the process.

#### How do you connect Jenkins Master and Agent?

- First, configure an agent node in Jenkins with its name, remote directory, and SSH connection details. Then configure SSH credentials and launch the agent to establish a connection with the controller.

#### What is Credential Binding?

- Credential Binding securely injects stored credentials like usernames, passwords, and API tokens into a Jenkins pipeline. It avoids hardcoding sensitive information in the Jenkinsfile.

#### What is GitHub Webhook?

- A GitHub Webhook is an HTTP callback that sends an automatic notification to Jenkins when an event occurs, such as a code push. Jenkins receives the notification and triggers the configured build or pipeline.