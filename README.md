# Java Maven CI/CD Pipeline – Jenkins, GitHub Actions & AWS EC2

## Project Overview

This project demonstrates how to automate the build, testing, packaging, and deployment of a Java application using Jenkins, GitHub Actions, Maven, and AWS EC2.

The project covers Continuous Integration (CI) using Jenkins and automated deployment (CD) using GitHub Actions.

Whenever a developer pushes code changes to GitHub, the configured GitHub Actions workflow is triggered. GitHub assigns the workflow jobs to a runner, which executes the automation steps and deploys the application artifact to an AWS EC2 instance.

## Technologies Used

- **Java 21** – Application development
- **Apache Maven** – Build automation and dependency management
- **JUnit 5** – Unit testing
- **Jenkins** – Continuous Integration
- **Git & GitHub** – Source code management
- **GitHub Actions** – Workflow automation and deployment
- **AWS EC2** – Application deployment environment
- **Linux** – Server environment

## Project Architecture

The project uses two automation workflows:

### 1. Continuous Integration – Jenkins

Jenkins automates the application build and verification process through a Declarative Pipeline.

The pipeline consists of the following stages:

| Stage | Description |
|---|---|
| Checkout | Retrieves the project source code through Jenkins SCM configuration. |
| Verify Environment | Checks Java, Git, and Maven versions. |
| Build | Compiles the Java application using Maven. |
| Test | Executes automated unit tests using JUnit. |
| Package | Packages the application into a JAR artifact. |

**Jenkins Pipeline Commands**

```bash
java -version
git --version
mvn -version

mvn clean compile
mvn test
mvn package -DskipTests
```

The pipeline also includes post-build actions to report successful or failed execution and confirm pipeline completion.

### 2. Continuous Deployment – GitHub Actions

GitHub Actions automates the deployment process to AWS EC2.

The deployment workflow follows this process:

1. A developer pushes updated source code to the GitHub repository.
2. The configured GitHub Actions workflow is triggered.
3. GitHub assigns the workflow job to an available runner.
4. The runner executes the configured workflow steps.
5. The application artifact is deployed to the AWS EC2 instance.

This reduces the need for manually transferring application artifacts and performing deployment steps after every code update.

## Project Structure

```text
java-maven-practical/
│
├── .github/
│   └── workflows/
│       └── GitHub Actions workflow files
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/
│   │           └── demo/
│   │               └── App.java
│   │
│   └── test/
│       └── java/
│           └── com/
│               └── demo/
│                   └── AppTest.java
│
├── target/
│   └── Maven build output and packaged artifacts
│
├── Jenkinsfile
└── pom.xml
```

## Application Details

The project contains a simple Java application.

The main class is `App.java`, which:

- Prints a welcome message: `Hello from Jenkins CI/CD`.
- Contains an addition method that accepts two integers and returns their sum.

The JUnit test class verifies the addition functionality by checking whether adding 5 and 5 returns 10.

## Run the Project Locally

### Prerequisites

Make sure the following tools are installed:

- Java JDK 21
- Apache Maven 3.9+
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/sngouda/java-maven-practical.git
```

### 2. Navigate to the Project

```bash
cd java-maven-practical
```

### 3. Compile the Application

```bash
mvn clean compile
```

### 4. Run Unit Tests

```bash
mvn test
```

### 5. Package the Application

```bash
mvn package -DskipTests
```

### 6. Run the Generated JAR

```bash
java -jar target/jenkins-maven-demo-1.0.jar
```

Expected output:

```text
Hello from Jenkins CI/CD
```

## Key Learnings

Through this project, I gained hands-on experience with:

- Creating Jenkins Declarative Pipelines.
- Integrating GitHub with Jenkins.
- Automating Maven build and testing stages.
- Managing Java and Maven environment configurations.
- Understanding JUnit-based unit testing.
- Working with GitHub Actions workflows and runners.
- Automating application deployment to AWS EC2.
- Understanding the CI/CD workflow from source code changes to application deployment.

## Project Repository

GitHub: https://github.com/sngouda/java-maven-practical

---

**Project Focus:** Learning and implementing CI/CD automation using Jenkins, GitHub Actions, Maven, and AWS EC2.
