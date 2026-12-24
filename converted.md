# **Day 1 – Complete Jenkins Fundamentals and Architecture**

Day 1 of 30

Beginner to Advanced

Ubuntu 24.04 + Docker

Today's objective is to understand Jenkins architecture from the fundamentals to production-level concepts and install Jenkins using Docker.

By the end of Day 1, you will be able to:

-   Explain Jenkins and its role in DevOps.

-   Understand CI, Continuous Delivery and Continuous Deployment.

-   Explain Jenkins controller-agent architecture.

-   Understand executors, nodes, workspaces, build queues and plugins.

-   Install Jenkins using Docker on Ubuntu 24.04.

-   Access Jenkins from your browser.

-   Create your first Freestyle job and Pipeline.

-   Understand Jenkins runtime Java versus application Java 17.

# **Part 1 – What is Jenkins?**

[Core Consulting | Start Your Digital Revolution](https://images.openai.com/static-rsc-4/a38kFKHFwAQuBtKiojzCiQnuFknFiKgSIpS93GJwBCNsP-gCXavVvKlugGwuhTwSB1G1LBVI0dNhfbPQuE-MCu-ErhUu2KM85FI89YYGrp6a3m7ASif68xCDn9UvE2J4c5V0tDA1JmeRBsZ8ndB4TxSA4PG3BxkdYJexzeUxV-I?purpose=inline)

**Jenkins** is an open-source automation server used to automate software development activities such as:

1.  Building applications.

2.  Running test cases.

3.  Performing code-quality analysis.

4.  Creating software packages.

5.  Building Docker images.

6.  Deploying applications.

7.  Sending notifications.

Jenkins is widely used in DevOps environments to implement Continuous Integration and Continuous Delivery (CI/CD).

### **Real-time example**

Suppose you are working as a DevOps Engineer in an organization.

Your developers are developing a Java application.

Without Jenkins, the team might manually perform these activities:

-   Download source code.

-   Compile Java code.

-   Run unit tests.

-   Generate a WAR file.

-   Copy the WAR file to Tomcat.

-   Restart the application.

With Jenkins, these activities can be automated.

```plaintext
Developer
   |
   | Push Code
   v
GitHub Repository
   |
   | Webhook
   v
Jenkins
   |
   | Checkout Source Code
   v
Maven Build
   |
   | Compile Java
   v
Unit Testing
   |
   | Package
   v
WAR File
   |
   | Deployment
   v
Apache Tomcat
   |
   v
Application Running
```

**Production scenario:** A developer pushes code to GitHub. Jenkins automatically detects the change, builds the application, runs tests and deploys the application to the required environment.

# **Part 2 – CI, Continuous Delivery and Continuous Deployment**

These are three important DevOps concepts.

## **2.1 Continuous Integration (CI)**

Continuous Integration means developers frequently integrate their code changes into a shared repository.

Every integration can trigger an automated build and test process.

Example:

-   Developer A pushes Java code.

-   Developer B pushes another change.

-   Jenkins detects the changes.

-   Jenkins checks out the source code.

-   Maven builds the application.

-   Unit tests execute.

The purpose is to identify problems early.

## **2.2 Continuous Delivery (CD)**

Continuous Delivery means that the application is automatically built, tested and prepared for release.

The final production release generally requires an approval or manual trigger.

## **2.3 Continuous Deployment**

Continuous Deployment means every change that passes all required automated checks can be automatically deployed to production.

[Few steps to get a Continuous Integration (CI/CD) pipeline working on GitLab | by Guilherme De Jesus Rafael | Medium](https://images.openai.com/static-rsc-4/IGnFVO4ihVWbb5Ef4-qIhSd0uk71s3RQhgvobjwjiH5X3BPePN_8RhfBlFkW33bLcL8TVRq5eXKtj9dFArwkVtHKkRw1a9FbGJsWw11S2vKUZp5FkVlyaiewoGohIPAErkbw_f06edr_vtlet2LYxTgiuqaI03-Sus_572_2cag?purpose=inline)

[medium.com](https://medium.com/%40guilhermedejesusrafael/learning-ci-cd-in-a-few-steps-24184fcbb6d8?utm_source=chatgpt.com)

| Feature | CI | Continuous Delivery | Continuous Deployment |
| --- | --- | --- | --- |
| Code integration | Yes | Yes | Yes |
| Automated build | Yes | Yes | Yes |
| Automated tests | Yes | Yes | Yes |
| Release-ready package | Optional | Yes | Yes |
| Production deployment | No | Usually approval | Automatic |

# **Part 3 – Jenkins architecture**

This is one of the most important topics for Jenkins interviews and real-time DevOps jobs.

## **3.1 High-level architecture**

[notes.kodekloud.com](https://notes.kodekloud.com/docs/Jenkins-For-Beginners/Jenkins-Setup-and-Interface/Jenkins-Architecture/page?utm_source=chatgpt.com)

Jenkins architecture mainly consists of:

1.  Jenkins Controller.

2.  Jenkins Agents.

3.  Nodes.

4.  Executors.

5.  Build Queue.

6.  Workspace.

7.  Plugins.

8.  Jobs and Pipelines.

Let's understand each component.

## **3.2 Jenkins Controller**

The Jenkins Controller is the central management component.

It is responsible for:

-   Providing the Jenkins web interface.

-   Managing users and permissions.

-   Managing jobs and pipelines.

-   Maintaining the build queue.

-   Scheduling builds on available executors.

-   Managing plugins.

-   Managing credentials.

-   Maintaining build history and configuration.

Example:

Suppose your company has 20 developers.

All 20 developers use the same Jenkins Controller to trigger their respective pipelines.

The controller manages and schedules their builds.

**Important production practice:** Avoid running heavy builds on the controller. Use dedicated agents for build execution.

## **3.3 Jenkins Agent**

An Agent is a machine or execution environment that performs tasks assigned by the controller.

Example:

Your organization has three agents.

| Agent | Responsibility |
| --- | --- |
| Agent 1 | Java and Maven builds |
| Agent 2 | Docker image builds |
| Agent 3 | Kubernetes deployments |

The controller schedules work on these agents according to labels, availability and configuration.

## **3.4 Jenkins Node**

A Node is a machine or execution environment connected to Jenkins.

It can be:

-   Physical server.

-   Virtual machine.

-   Docker container.

-   Kubernetes pod.

The controller itself is also represented as a node.

An agent is a node configured to execute work on behalf of the controller.

## **3.5 Jenkins Executor**

An Executor is a slot that allows Jenkins to execute a build task.

Example:

Suppose Agent 1 has two executors.

It can execute two independent build tasks simultaneously, assuming resources and scheduling permit.

```plaintext
             JENKINS CONTROLLER
                     |
                BUILD QUEUE
                     |
             SCHEDULER
                     |
          +----------+----------+
          |                     |
          v                     v
       AGENT 1               AGENT 2
       2 Executors           1 Executor
          |                     |
       Job A                  Job C
       Job B                  Job D (waiting)
```

In this example, Agent 1 can execute two builds concurrently, while Agent 2 can execute one.

**Interview point:** More executors do not automatically mean better performance. CPU, RAM, disk I/O and external services must support the additional workload.

## **3.6 Build Queue**

The Build Queue contains jobs waiting for execution.

Example:

-   Agent 1 has two executors.

-   Both executors are busy.

-   A third job is triggered.

-   The third job waits in the queue until a suitable executor becomes available.

## **3.7 Workspace**

A Workspace is the directory where Jenkins performs build operations.

Example:

```plaintext
/var/jenkins_home/workspace/
```

A job may have a workspace such as:

```plaintext
/var/jenkins_home/workspace/java-build/
```

It may contain:

```plaintext
java-build/
├── pom.xml
├── src/
├── target/
└── Jenkinsfile
```

Note: Workspaces are associated with agents. The actual path depends on the agent's remote root directory and job configuration.

## **3.8 Plugins**

Plugins extend Jenkins functionality.

Examples:

| Plugin | Purpose |
| --- | --- |
| Git | Git repository integration |
| Pipeline | Pipeline execution |
| Maven Integration | Maven job integration |
| Credentials Binding | Secure credentials access |
| SSH Build Agents | SSH agent connectivity |
| Docker Pipeline | Docker pipeline integration |
| Kubernetes | Dynamic Kubernetes agents |
| Email Extension | Email notifications |

## **3.9 Jenkins Jobs and Pipelines**

**Job:** A configured unit of work in Jenkins.

Examples:

-   Build Java Application.

-   Deploy to Tomcat.

-   Create Docker Image.

**Pipeline:** An automated sequence of stages and steps.

Example:

```plaintext
Checkout
   |
   v
Build
   |
   v
Test
   |
   v
Code Analysis
   |
   v
Package
   |
   v
Deploy
```

**Jenkinsfile:** A text file that defines the pipeline as code, usually stored in the application's Git repository.

# **Part 4 – Java compatibility: Jenkins runtime vs Java 17 application**

Important production concept

This is a very important distinction. Many beginners make mistakes here.

**Jenkins does not need to run on the same Java version that your application uses.**

There are two separate Java environments.

## **4.1 Java for running Jenkins**

Jenkins itself is a Java application.

It needs a supported Java Runtime Environment (JRE) or JDK to run its controller and agents.

As of December 2026, the current Jenkins support policy lists Java 21 and Java 25 for current releases. Java 17 support has ended for newer Jenkins releases.

Jenkins+1

For our course, we will use:

-   Jenkins runtime: Java 21.

-   Application development: Java 17.

## **4.2 Java for application development**

Suppose your developers develop a Java 17 application.

The application must be compiled and tested using a compatible Java 17 development environment.

Jenkins can run on Java 21 while building a Java 17 application.

```plaintext
              JENKINS ENVIRONMENT
                      |
                Java 21 Runtime
                      |
                Jenkins Server
                      |
                      v
               Build Execution
                      |
                      v
              APPLICATION ENVIRONMENT
                      |
                Java 17 JDK
                      |
                Maven Build
                      |
                      v
                 Java 17 WAR
                      |
                      v
                 TOMCAT SERVER
```

## **4.3 Java compatibility table**

| Component | Java version |
| --- | --- |
| Jenkins Controller | 21 |
| Jenkins Agent runtime | 21 or supported version |
| Java application | 17 |
| Maven application compiler | 17 |
| Tomcat application runtime | Java 17 compatible |
| Jenkins Docker image | LTS JDK 21 |

**Remember:**

-   Jenkins Java = Java used to run Jenkins.

-   Application Java = Java used to compile and execute your application.

-   Maven Java = Java used by Maven to run and compile the application.

These versions can be different.

Official documentation: [Jenkins Java Support Policy](https://www.jenkins.io/doc/administration/requirements/java/?utm_source=chatgpt.com) and [Jenkins explanation of separate Java environments](https://www.jenkins.io/blog/2024/06/11/require-java-17/?utm_source=chatgpt.com).

# **Part 5 – Jenkins installation using Docker on Ubuntu 24.04**

Now let's perform the practical installation.

## **5.1 Understand the installation architecture**

```plaintext
             UBUNTU 24.04 SERVER
                     |
                     v
                 DOCKER ENGINE
                     |
                     v
             JENKINS CONTAINER
             -----------------
             Jenkins Controller
             Java 21 Runtime
             Jenkins UI
             Plugins
             Jobs
             Credentials
                     |
                     v
              DOCKER VOLUME
              jenkins_home
                     |
                     v
            Persistent Jenkins Data
```

### **Prerequisites**

| Requirement | Recommended |
| --- | --- |
| OS | Ubuntu 24.04 |
| CPU | 2–4 cores for lab |
| RAM | 4 GB minimum recommended |
| Disk | 20 GB or more for this lab |
| Docker | Docker Engine |
| Jenkins | Current LTS |
| Java runtime | Java 21 |
| Application Java | Java 17 |

## **5.2 Step 1 – Check Ubuntu version**

Open your Ubuntu terminal.

Command:

```bash
lsb_release -a
```

Explanation:

-   `lsb_release` displays Linux distribution information.

-   `-a` displays all available details.

Expected output:

```plaintext
Distributor ID: Ubuntu
Description: Ubuntu 24.04 LTS
Release: 24.04
Codename: noble
```

Check system resources:

```bash
free -h
```

This displays available RAM.

```bash
df -h
```

This displays disk usage.

```bash
nproc
```

This displays the number of available CPU processing units.

## **5.3 Step 2 – Check Docker installation**

```bash
docker --version
```

If Docker is already installed, you should see its version.

Check Docker service:

```bash
sudo systemctl status docker
```

If Docker is not installed, follow the next steps.

## **5.4 Step 3 – Install Docker Engine**

First update Ubuntu packages.

```bash
sudo apt update
```

Install required packages:

```bash
sudo apt install -y ca-certificates curl
```

Create Docker's keyring directory:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker's official signing key:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc
```

Give the key read permissions:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the official Docker repository:

```bash
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Explanation:

-   `dpkg --print-architecture` identifies your CPU architecture.

-   `/etc/os-release` provides Ubuntu version information.

-   `stable` selects Docker's stable repository.

-   `tee` writes the repository configuration.

Update package information:

```bash
sudo apt update
```

Install Docker:

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Start Docker:

```bash
sudo systemctl enable --now docker
```

Verify:

```bash
sudo docker run hello-world
```

If you see the Docker Hello World success message, Docker is working.

Official installation reference: [Docker Engine installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/?utm_source=chatgpt.com).

## **5.5 Step 4 – Configure Docker access**

To run Docker commands without `sudo`:

```bash
sudo usermod -aG docker $USER
```

Explanation:

-   `usermod` modifies a user account.

-   `-aG` appends the user to an additional group.

-   `docker` is the Docker group.

-   `$USER` represents the current Linux user.

Log out and log back in, or run:

```bash
newgrp docker
```

Verify:

```bash
docker ps
```

Security note: Membership in the Docker group grants highly privileged access to the host. Restrict this to trusted administrators.

## **5.6 Step 5 – Create a Jenkins Docker network**

```bash
docker network create jenkins
```

Check:

```bash
docker network ls
```

Why do we create a network?

Later, we will connect Jenkins, Docker build services and other lab containers using a dedicated Docker network.

## **5.7 Step 6 – Create Jenkins persistent storage**

This is extremely important.

If you delete a Jenkins container without persistent storage, Jenkins configuration and jobs may be lost.

Create a Docker volume:

```bash
docker volume create jenkins_home
```

Verify:

```bash
docker volume ls
```

Inspect:

```bash
docker volume inspect jenkins_home
```

The volume stores:

-   Jenkins configuration.

-   Jobs and pipelines.

-   Installed plugins.

-   Credentials configuration.

-   Build history.

-   User configuration.

## **5.8 Step 7 – Download Jenkins LTS image**

We will use the official Jenkins LTS image with Java 21.

```bash
docker pull jenkins/jenkins:lts-jdk21
```

Verify:

```bash
docker images
```

Why Java 21?

Because this is the runtime we have selected for the current Jenkins LTS lab.

Reference: [Official Jenkins Docker installation guide](https://www.jenkins.io/doc/book/installing/docker/?utm_source=chatgpt.com).

## **5.9 Step 8 – Run Jenkins container**

Execute:

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  --network jenkins \
  -p 8080:8080 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk21
```

Let's understand every parameter.

| Parameter | Explanation |
| --- | --- |
| `docker run` | Creates and starts a container |
| `-d` | Runs in background |
| `--name jenkins` | Sets container name |
| `--restart unless-stopped` | Restarts automatically unless manually stopped |
| `--network jenkins` | Connects to the Jenkins network |
| `-p 8080:8080` | Maps host port to container port |
| `-v` | Mounts persistent storage |
| `jenkins/jenkins:lts-jdk21` | Jenkins LTS image |

**Why are we not mapping port 50000?**

We are initially using a standalone controller. Port 50000 is commonly used for inbound agent connections, which we will cover when we configure distributed agents.

## **5.10 Step 9 – Verify Jenkins container**

Check running containers:

```bash
docker ps
```

Expected:

```plaintext
CONTAINER ID   IMAGE
xxxxxxxx       jenkins/jenkins:lts-jdk21
```

Check logs:

```bash
docker logs jenkins
```

Follow logs continuously:

```bash
docker logs -f jenkins
```

Press `Ctrl + C` to stop following the logs. This does not stop the container.

Check container details:

```bash
docker inspect jenkins
```

Check resource usage:

```bash
docker stats jenkins
```

## **5.11 Step 10 – Access Jenkins dashboard**

Open a browser.

If Jenkins runs on your local Ubuntu machine:

```plaintext
http://localhost:8080
```

If Jenkins runs on a remote Ubuntu server:

```plaintext
http://YOUR_SERVER_IP:8080
```

For example:

```plaintext
http://192.168.1.100:8080
```

Use the actual IP of your server.

[Instalación | Open SecDevOps](https://images.openai.com/static-rsc-4/FX17oYBHGRJBnzDZK_dZz3lDhk-3HHBQZN9h3J8A-8cJWpPCaiB8bfe9PbEc1YGmTm52GrSiPRO15X_qyG7fieDdB-HotYaHr50qTWE-IL1e1pzwqkj8ae_R8EnJaySuaU7rbBCXAtIZGjZf7E6BShD_1PqFLZLHTdkYOH6V_mw?purpose=inline)

[opensecdevops.com](https://opensecdevops.com/docs/infrastructura/jenkins/instalacion/?utm_source=chatgpt.com)

## **5.12 Step 11 – Unlock Jenkins**

Get the initial administrator password:

```bash
docker exec jenkins \
cat /var/jenkins_home/secrets/initialAdminPassword
```

Explanation:

-   `docker exec` executes a command inside a running container.

-   `jenkins` identifies the container.

-   `cat` reads the password file.

Copy the password and paste it into the Jenkins browser page.

Next:

1.  Click Install suggested plugins.

2.  Wait for plugin installation.

3.  Create your first administrator account.

4.  Configure the Jenkins URL.

5.  Click Save and Finish.

6.  Start using Jenkins.

[How to Install Jenkins on Ubuntu 24.04: Step-by-Step | Cherry Servers](https://images.openai.com/static-rsc-4/LKdoAb64hVdGTlNFlBgF5toFzDNAT6mAZ-ENY06oSPq3V_UWTKiAWHsiDdIIYWdJJC_I6Cj6on3aSIR5u36onJaVxyBJQhxqVdrbzeZVbcIw20pDKfV9_1B9vQd7M9UkDDvjSdAEytq4me3QWUl7h80sSflwRqaFUJsWRiQGJvQ?purpose=inline)

[cherryservers.com](https://www.cherryservers.com/blog/install-jenkins-ubuntu?utm_source=chatgpt.com)

Installation practical complete

# **Part 6 – Verify Jenkins Java runtime and application Java 17**

Now let's verify both Java environments separately.

## **6.1 Check Java version inside Jenkins container**

```bash
docker exec jenkins java -version
```

Expected:

```plaintext
openjdk version "21..."
```

This is the Java version used to run Jenkins.

Check Java location:

```bash
docker exec jenkins which java
```

Check Jenkins version:

```bash
docker exec jenkins jenkins-plugin-cli --version
```

For the Jenkins core version, use the Jenkins dashboard footer or:

```bash
docker exec jenkins bash -c \
'curl -s http://localhost:8080/api/json'
```

You can also inspect the version from the UI under Manage Jenkins.

## **6.2 Install Java 17 on Ubuntu**

Our application will use Java 17.

On the Ubuntu host:

```bash
sudo apt update
```

Install JDK 17:

```bash
sudo apt install -y openjdk-17-jdk
```

Verify:

```bash
java -version
```

Check compiler:

```bash
javac -version
```

Expected:

```plaintext
javac 17.x.x
```

Find Java installation:

```bash
readlink -f $(which java)
```

Check Java environment:

```bash
echo $JAVA_HOME
```

If `JAVA_HOME` is not configured, set it:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
```

Add Java to PATH:

```bash
export PATH=$JAVA_HOME/bin:$PATH
```

Verify:

```bash
echo $JAVA_HOME
java -version
```

For a permanent setting, add the export commands to `~/.bashrc`.

**Important:** Installing Java 17 on Ubuntu does not automatically install Java 17 inside the Jenkins container.

When we build applications, we will configure a dedicated Jenkins agent or build container with JDK 17. This keeps the Jenkins runtime independent from the application build environment.

## **6.3 Verify the two environments**

**Jenkins container**

Java 21

```bash
docker exec jenkins java -version
```

**Ubuntu application environment**

Java 17

```bash
java -version
```

# **Part 7 – Jenkins important directories and files**

Every Jenkins administrator should understand the Jenkins Home directory.

Inside the Docker container:

```bash
docker exec -it jenkins bash
```

Now execute:

```bash
cd /var/jenkins_home
```

List files:

```bash
ls -la
```

Important directory structure:

```plaintext
/var/jenkins_home/
|
+-- config.xml
|
+-- jobs/
|    |
|    +-- project-1/
|    |    +-- config.xml
|    |    +-- builds/
|    |
|    +-- project-2/
|
+-- plugins/
|
+-- users/
|
+-- secrets/
|
+-- nodes/
|
+-- workspace/
|
+-- logs/
|
+-- fingerprints/
|
+-- updates/
|
+-- queue.xml
```

### **Important files and directories**

| Path | Purpose |
| --- | --- |
| `config.xml` | Main Jenkins configuration |
| `jobs/` | Job configurations and build records |
| `plugins/` | Installed plugins |
| `users/` | User information |
| `secrets/` | Jenkins secret material |
| `nodes/` | Node configuration |
| `workspace/` | Build workspaces |
| `logs/` | Jenkins logs, where configured |
| `fingerprints/` | Artifact fingerprint records |

Check Jenkins configuration:

```bash
cat config.xml
```

Exit the container:

```bash
exit
```

**Production note:** Never casually delete or edit Jenkins files under `JENKINS_HOME`. Back up the directory or volume before making changes.

# **Part 8 – Create your first Jenkins Freestyle job**

Now we will create a real job.

[QMetry Test Management | Jenkins plugin](https://images.openai.com/static-rsc-4/fumUQUNEa94XUrjLUd9aPWBRsc7BkbG3RQoVu7KJf_2kw5Wc6gLQcb3eo14Q7gfC7xoc3-y8H1uzjOi9vJ64-kj-ZKsRrQBWnUlAYrln7Xj5PlxwAXfoLusLwC8-FsX4hacz3FJUBfYwt6mMyBwpogY-F571BOUT-eosE4SRGNo?purpose=inline)

[plugins.jenkins.io](https://plugins.jenkins.io/qmetry-test-management?utm_source=chatgpt.com)

### **Step 1 – Open Jenkins dashboard**

Navigate to:

```plaintext
http://localhost:8080
```

### **Step 2 – Create a new job**

1.  Click New Item.

2.  Enter the name:

```plaintext
day1-first-job
```

3.  Select Freestyle project.

4.  Click OK.

### **Step 3 – Configure the job**

Scroll down to Build Steps.

Select:

**Add build step → Execute shell**

Enter:

```bash
echo "Welcome to Jenkins Day 1"

echo "Learning Jenkins CI/CD"

echo "Jenkins version:"
```

Add another command:

```bash
date

whoami

pwd
```

Click Save.

### **Step 4 – Execute the job**

Click:

```plaintext
Build Now
```

### **Step 5 – Check build output**

Click the build number and select Console Output.

Expected output:

```plaintext
Welcome to Jenkins Day 1
Learning Jenkins CI/CD

Jenkins version:

Wed Dec 24 ...
jenkins
...
Finished: SUCCESS
```

Congratulations! You have created your first Jenkins job.

### **What happened internally?**

```plaintext
User clicks Build Now
        |
        v
Jenkins receives request
        |
        v
Build enters queue
        |
        v
Executor is allocated
        |
        v
Build workspace is prepared
        |
        v
Shell commands execute
        |
        v
Console output generated
        |
        v
Build result: SUCCESS
```

# **Part 9 – Create your first Jenkins Pipeline**

Freestyle jobs are useful for understanding the basics. For modern DevOps environments, you should learn Pipeline as Code.

A Pipeline defines the stages and steps of your CI/CD workflow.

[About Blue Ocean](https://images.openai.com/static-rsc-4/HmWBeH0cIrZJ5DhWPSuT_6rIuSXFDFEXkqNjdYbvoHXw9y7ZaENBk4u1_XyL6MZ3ZY8dE8Y8nwhxJaS3Vwc5A2X2paN3-sisQrpx7b7ARM-m1GIAh4Lvffpyb7AqAFrixJf4F4HqnZMSJzPe0pkgwRIrFG3aNi3OxAfDLZdrPcU?purpose=inline)

[jenkins.io](https://jenkins.io/projects/blueocean/about?utm_source=chatgpt.com)

### **Step 1 – Create Pipeline job**

1.  Click New Item.

2.  Name it:

```plaintext
day1-first-pipeline
```

3.  Select Pipeline.

4.  Click OK.

### **Step 2 – Add Jenkins Pipeline script**

Scroll down to Pipeline.

Select:

```plaintext
Definition: Pipeline script
```

Paste the following code:

```groovy
pipeline {

    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Welcome to Jenkins'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Unit Tests'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
```

### **Step 3 – Execute the Pipeline**

Click Save.

Click Build Now.

Open Console Output.

Expected:

```plaintext
[Pipeline] Start
[Pipeline] stage
[Pipeline] { (Welcome)
Welcome to Jenkins
[Pipeline] }
[Pipeline] { (Build)
Building Java Application
[Pipeline] }
[Pipeline] { (Test)
Running Unit Tests
[Pipeline] }
[Pipeline] { (Deploy)
Deploying Application
[Pipeline] }
Pipeline completed successfully
Finished: SUCCESS
```

### **Step 4 – Understand the Pipeline code**

| Syntax | Meaning |
| --- | --- |
| `pipeline` | Defines a Declarative Pipeline |
| `agent any` | Selects any eligible agent |
| `stages` | Contains pipeline stages |
| `stage` | Defines a stage |
| `steps` | Contains execution steps |
| `echo` | Prints a message |
| `post` | Defines post-build actions |
| `success` | Runs after successful completion |
| `failure` | Runs after failed completion |

**Important:** In this initial lab, `agent any` may use the controller's built-in node. In production, we will assign dedicated agents and labels.

# **Part 10 – Jenkins ports and networking**

Understand the following ports.

| Port | Purpose |
| --- | --- |
| 8080 | Jenkins web interface |
| 50000 | Traditional inbound agent TCP communication |
| 443 | HTTPS when configured through a reverse proxy |
| 22 | SSH agent connection or remote server administration |

Check port mapping:

```bash
docker port jenkins
```

Expected:

```plaintext
8080/tcp -> 0.0.0.0:8080
```

Check listening ports on Ubuntu:

```bash
sudo ss -tulpn
```

Check Jenkins from Ubuntu:

```bash
curl -I http://localhost:8080
```

Expected HTTP response:

```plaintext
HTTP/1.1 403 Forbidden
```

A 403 can be normal because Jenkins may require authentication. It confirms that the HTTP service is responding.

If accessing remotely, make sure your firewall and cloud security group permit access from your trusted network. Do not expose an unsecured Jenkins controller publicly.

# **Part 11 – Jenkins real-time DevOps production scenario**

Imagine you joined an organization as a DevOps Engineer.

Your organization has:

-   10 developers.

-   3 application environments.

-   1 Jenkins Controller.

-   3 Jenkins Agents.

-   GitHub source control.

-   Maven build system.

-   SonarQube code analysis.

-   Nexus artifact repository.

-   Docker registry.

-   Kubernetes production environment.

Your responsibility is to automate application delivery.

### **Production architecture**

```plaintext
                 DEVELOPERS
                     |
                     v
               GITHUB REPOSITORY
                     |
                  WEBHOOK
                     |
                     v
             JENKINS CONTROLLER
                     |
              BUILD SCHEDULER
                     |
         +-----------+-----------+
         |           |           |
         v           v           v
      AGENT 1     AGENT 2     AGENT 3
      Maven       Docker      Kubernetes
         |           |           |
         v           v           v
      Compile     Build       Deploy
      Test        Image       Application
         |           |           |
         v           v           v
      SonarQube   Registry    Kubernetes
         |
         v
       Nexus
         |
         v
    ARTIFACT STORAGE
```

### **What happens when a developer pushes code?**

| Step | Activity | Responsible component |
| --- | --- | --- |
| 1 | Developer pushes source code | GitHub |
| 2 | Webhook triggers build | GitHub |
| 3 | Pipeline is scheduled | Controller |
| 4 | Source code checkout | Agent |
| 5 | Java compilation | Maven |
| 6 | Unit tests | Maven |
| 7 | Code quality check | SonarQube |
| 8 | Artifact creation | Maven |
| 9 | Artifact storage | Nexus |
| 10 | Image creation | Docker |
| 11 | Application deployment | Kubernetes |
| 12 | Health verification | Testing tools |
| 13 | Notifications | Jenkins |

This is the type of end-to-end workflow you will build throughout this course.

# **Part 12 – Jenkins administration commands**

As a Jenkins administrator, you should know these commands.

### **Docker container management**

| Command | Purpose |
| --- | --- |
| `docker ps` | Check running containers |
| `docker ps -a` | Check all containers |
| `docker start jenkins` | Start Jenkins |
| `docker stop jenkins` | Stop Jenkins |
| `docker restart jenkins` | Restart Jenkins |
| `docker logs jenkins` | View logs |
| `docker logs -f jenkins` | Follow logs |
| `docker exec -it jenkins bash` | Enter Jenkins container |
| `docker inspect jenkins` | Inspect container |
| `docker stats jenkins` | Check resource usage |
| `docker port jenkins` | Check port mapping |

### **Jenkins service management**

```bash
# Restart Jenkins container
docker restart jenkins

# Check status
docker ps

# Follow Jenkins logs
docker logs -f jenkins

# Enter Jenkins container
docker exec -it jenkins bash

# Check Java version
docker exec jenkins java -version

# Check Jenkins home
docker exec jenkins ls -la /var/jenkins_home

# Exit container
exit
```

### **Backup Jenkins data**

For this Docker lab, create a backup of the Jenkins volume.

First stop Jenkins:

```bash
docker stop jenkins
```

Create backup:

```bash
docker run --rm \
  -v jenkins_home:/data:ro \
  -v "$PWD":/backup \
  ubuntu:24.04 \
  tar -czf /backup/jenkins-home-backup.tar.gz -C /data .
```

Start Jenkins again:

```bash
docker start jenkins
```

Verify backup:

```bash
ls -lh jenkins-home-backup.tar.gz
```

This is a basic offline backup. Production backups should also cover configuration, encryption keys, credentials dependencies and recovery testing.

# **Part 13 – Troubleshooting real-time Jenkins problems**

These are common issues faced by DevOps Engineers.

| Problem | Possible reason | Troubleshooting |
| --- | --- | --- |
| Jenkins page not opening | Container stopped | `docker ps -a` |
| Connection refused | Port not listening | `docker port jenkins` |
| Jenkins startup failure | Java incompatibility | `docker logs jenkins` |
| Out of memory | Insufficient RAM | `docker stats jenkins` |
| Disk full | Build history and artifacts | `df -h` |
| Build stuck in queue | No available executor | Check nodes and executors |
| Git checkout failed | Authentication issue | Check credentials |
| Maven command not found | Maven unavailable on agent | Configure Maven |
| Permission denied | Filesystem permissions | Check ownership |
| Plugin installation failed | Network or dependency issue | Check Jenkins logs |

## **Practical troubleshooting examples**

**Problem 1: Jenkins is not starting.**

Execute:

```bash
docker ps -a
```

Check logs:

```bash
docker logs jenkins
```

Check Java:

```bash
docker exec jenkins java -version
```

If the container is not running, investigate the startup logs before restarting it.

**Problem 2: Jenkins dashboard is not accessible.**

```bash
sudo ss -tulpn | grep 8080
```

Check container port:

```bash
docker port jenkins
```

Check HTTP connectivity:

```bash
curl -I http://localhost:8080
```

**Problem 3: Jenkins build is waiting in queue.**

Check:

1.  Are executors available?

2.  Is the agent online?

3.  Does the agent have the required label?

4.  Is the node temporarily offline?

5.  Are there resource restrictions?

**Problem 4: Jenkins has insufficient memory.**

```bash
free -h
```

```bash
docker stats jenkins
```

Check whether the host or container has sufficient memory. Avoid increasing the executor count without checking resource capacity.

# **Part 14 – Day 1 practical exercises with solutions**

Try these exercises yourself before looking at the solutions.

## **Exercise 1 – Check Docker**

**Question:** How do you check the installed Docker version?

Solution

```bash
docker --version
```

## **Exercise 2 – List Jenkins container**

**Question:** How do you check whether Jenkins is running?

Solution

```bash
docker ps
```

## **Exercise 3 – Enter Jenkins container**

**Question:** How do you enter the Jenkins container?

Solution

```bash
docker exec -it jenkins bash
```

## **Exercise 4 – Check Jenkins Java version**

**Question:** How do you check the Java version used by Jenkins?

Solution

```bash
docker exec jenkins java -version
```

## **Exercise 5 – Check Java 17**

**Question:** How do you check Java 17 on Ubuntu?

Solution

```bash
java -version
javac -version
```

## **Exercise 6 – Restart Jenkins**

**Question:** How do you restart Jenkins?

Solution

```bash
docker restart jenkins
```

## **Exercise 7 – Check Jenkins logs**

**Question:** How do you continuously monitor Jenkins logs?

Solution

```bash
docker logs -f jenkins
```

## **Exercise 8 – Create Jenkins backup**

**Question:** What is the persistent Jenkins data location?

Solution

```plaintext
/var/jenkins_home
```

In our Docker setup, this directory is backed by the `jenkins_home` Docker volume.

# **Part 15 – 20 Jenkins interview questions and answers**

These are important for DevOps Engineer interviews.

**Q1. What is Jenkins?**

Jenkins is an open-source automation server used for continuous integration and continuous delivery. It automates building, testing and deploying applications.

**Q2. What is CI/CD?**

CI means Continuous Integration, while CD means Continuous Delivery or Continuous Deployment. They automate the software delivery lifecycle.

**Q3. What is Jenkins Controller?**

The controller is the central management component responsible for scheduling jobs, managing configurations, plugins, credentials and agents.

**Q4. What is a Jenkins Agent?**

An agent is a machine or execution environment that executes build and deployment tasks assigned by the controller.

**Q5. What is an Executor?**

An executor is a slot that allows Jenkins to execute a build task.

**Q6. What is a Jenkins Node?**

A node represents a machine or execution environment connected to Jenkins. It can be a physical machine, VM, container or Kubernetes pod.

**Q7. What is Jenkins Workspace?**

Workspace is the directory where Jenkins checks out source code and executes build operations.

**Q8. What is a Jenkins Plugin?**

A plugin extends Jenkins functionality. For example, the Git plugin provides Git repository integration.

**Q9. What is a Jenkins Job?**

A job is a configured task in Jenkins, such as building an application or deploying it.

**Q10. What is Jenkins Pipeline?**

Pipeline is a collection of automated stages and steps defining the software delivery workflow.

**Q11. What is Jenkinsfile?**

Jenkinsfile is a text file containing pipeline definitions. It is commonly stored in the source code repository.

**Q12. What is a Build Queue?**

A Build Queue holds jobs waiting for an available suitable executor.

**Q13. What is the default Jenkins port?**

Jenkins commonly uses port 8080 for its web interface.

**Q14. What is Jenkins Home?**

Jenkins Home is the directory where Jenkins stores configuration, jobs, plugins, users, build history and other data.

**Q15. What is the difference between Controller and Agent?**

The controller manages and schedules jobs, whereas agents execute the assigned jobs.

**Q16. Can Jenkins run inside Docker?**

Yes. Jenkins provides an official Docker image that can be used to run Jenkins inside a container.

**Q17. Why do we use Docker volumes with Jenkins?**

Volumes persist Jenkins data even if the Jenkins container is deleted or recreated.

**Q18. Can Jenkins run on Java 21 while building a Java 17 application?**

Yes. Jenkins can run using Java 21 while a separately configured build environment uses Java 17 to compile the application.

**Q19. What happens if all Jenkins executors are busy?**

New jobs wait in the build queue until a suitable executor becomes available.

**Q20. How do you troubleshoot a Jenkins build failure?**

Check Console Output, Jenkins system logs, agent availability, workspace permissions, credentials, plugin compatibility and build tool configuration.

# **Part 16 – Day 1 knowledge assessment**

Test your understanding.

**Day 1 quiz**

8/8 answered

**1****.** **Which component schedules Jenkins jobs?**

Agent

Controller

Workspace

Plugin

**Correct**

The controller manages scheduling and assigns builds to suitable executors.

**2****.** **Which component executes a build?**

Controller only

Build Queue

Agent

Dashboard

**Correct**

An agent executes tasks assigned by the controller.

**3****.** **What is the default Jenkins web port?**

22

8080

3306

5000

**Correct**

Port 8080 is the commonly used Jenkins web interface port.

**4****.** **Which directory stores Jenkins data?**

/tmp

/etc/docker

/var/jenkins\_home

/home/root

**Correct**

Our Docker installation uses /var/jenkins\_home backed by a persistent volume.

**5****.** **Can Jenkins running on Java 21 build a Java 17 application?**

No

Yes

Only with Java 25

Only with Tomcat

**Correct**

Jenkins runtime and application build JDK are separate environments.

**6****.** **What is Jenkinsfile?**

Docker image

Pipeline as Code file

Linux service

Java compiler

**Correct**

Jenkinsfile defines pipeline stages and steps as code.

**7****.** **What happens when all suitable executors are busy?**

All jobs fail

Jobs wait in queue

Jenkins shuts down

Plugins are disabled

**Correct**

Jobs wait until a suitable executor becomes available.

**8****.** **Why use a Docker volume?**

To increase CPU

To persist Jenkins data

To install Git

To expose port 22

**Correct**

A volume preserves Jenkins data independently of the container lifecycle.

# **8****/****8** **correct**

Retry quiz

# **Day 1 – Final checklist**

**Your Day 1 progress**

# **0****%**

Understand Jenkins and CI/CD concepts

Understand Controller, Agent, Node and Executor

Understand Jenkins Queue and Workspace

Install Docker on Ubuntu 24.04

Run Jenkins LTS using Docker

Unlock Jenkins and install suggested plugins

Verify Jenkins Java 21 runtime

Install and verify Java 17 on Ubuntu

Create first Freestyle job

Create first Jenkins Pipeline

Understand Jenkins Home and Docker volumes

Complete troubleshooting exercises

Answer the 20 interview questions

Complete the knowledge assessment

0 of 14 completed

## **Day 2 – Next lesson**

Upcoming

# **Jenkins Administration and Job Management**

Topics:

-   Jenkins Dashboard and UI.

-   Manage Jenkins in depth.

-   System Configuration.

-   Global Tool Configuration.

-   Jenkins plugins installation and management.

-   Freestyle jobs in depth.

-   Build parameters.

-   Build triggers.

-   Poll SCM vs GitHub Webhooks.

-   Build history and console output.

-   Workspace management.

-   Real-time production job creation.

-   Troubleshooting and 20 interview questions.

Continue to Day 2

**My advice:** Complete the Docker installation and both Jenkins jobs today. Do not rush into advanced pipelines until you understand the controller, agent, executor and workspace concepts.

Your next major milestone is configuring Jenkins Controller and Agents on separate machines, which is a core production DevOps skill.