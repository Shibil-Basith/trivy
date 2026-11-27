# Trivy Practical Lab

## Introduction

In this practical session, you will learn how to use **Trivy** to scan
Docker images for known security vulnerabilities.

You will complete three demonstrations:

1.  Scan existing images from Docker Hub.
2.  Build your own Docker image and scan it.
3.  Integrate Trivy into a Jenkins pipeline.

> **Important:** Trivy findings depend on the image version and the
> vulnerability database at the time of scanning. Your results may be
> different from your classmates' results.

------------------------------------------------------------------------

## Prerequisites

Make sure you have the following tools installed:

-   Docker
-   Trivy
-   A terminal or command prompt
-   Jenkins (for Demo 3)

For the Jenkins demo, Docker and Trivy must be available on the machine
or Jenkins agent that runs the pipeline. The Jenkins user must also be
able to access the Docker daemon.

Check the installations:

``` bash
docker --version
trivy --version
```

------------------------------------------------------------------------

# Demo 1 -- Scan Existing Docker Hub Images

## Objective

Scan existing Docker images and identify vulnerabilities in application
libraries, without including operating-system packages in this exercise.

We will use:

-   `nginx:latest`
-   `python:3.12-slim`

### Step 1: Download the images

``` bash
docker pull nginx:latest
docker pull python:3.12-slim
```

Check the downloaded images:

``` bash
docker images
```

### Step 2: Scan the Nginx image

``` bash
trivy image \
  --scanners vuln \
  --pkg-types library \
  --severity HIGH,CRITICAL \
  nginx:latest
```

### Step 3: Scan the Python image

``` bash
trivy image \
  --scanners vuln \
  --pkg-types library \
  --severity HIGH,CRITICAL \
  python:3.12-slim
```

### Understand the command flags

  -----------------------------------------------------------------------
  Flag or option                      Purpose
  ----------------------------------- -----------------------------------
  `image`                             Tells Trivy to scan a container
                                      image.

  `--scanners vuln`                   Runs vulnerability scanning.

  `--pkg-types library`               Scans application libraries and
                                      dependencies, rather than OS
                                      packages.

  `--severity HIGH,CRITICAL`          Selects HIGH and CRITICAL severity
                                      findings.
  -----------------------------------------------------------------------

**Remember:** Severity filtering does not mean that vulnerabilities of
other severities do not exist. They are simply not included in this
report.

### Step 4: Generate reports in different formats

**Table format**

Table is the default terminal output. You can specify it explicitly:

``` bash
trivy image \
  --scanners vuln \
  --pkg-types library \
  --severity HIGH,CRITICAL \
  --format table \
  nginx:latest
```

**JSON format**

``` bash
trivy image \
  --scanners vuln \
  --pkg-types library \
  --severity HIGH,CRITICAL \
  --format json \
  -o nginx-report.json \
  nginx:latest
```

**SARIF format**

``` bash
trivy image \
  --scanners vuln \
  --pkg-types library \
  --severity HIGH,CRITICAL \
  --format sarif \
  -o nginx-report.sarif \
  nginx:latest
```

### Understand the output options

  -----------------------------------------------------------------------
  Option                              Purpose
  ----------------------------------- -----------------------------------
  `--format table`                    Displays a readable table in the
                                      terminal.

  `--format json`                     Produces structured JSON output for
                                      scripts and other tools.

  `--format sarif`                    Produces SARIF output for
                                      compatible security platforms.

  `-o filename`                       Saves the report to the specified
                                      file instead of printing it to the
                                      terminal.
  -----------------------------------------------------------------------

Other output options include `template`, which can be used to create
customized reports.

List the generated files:

``` bash
ls -lh
```

View the JSON report:

``` bash
cat nginx-report.json
```

### Questions

1.  What is the difference between an OS package and an application
    library?
2.  Why might the Nginx and Python images show different findings?
3.  What is the difference between table and JSON output?
4.  Why might a vulnerability appear in one scan but not another?

------------------------------------------------------------------------

# Demo 2 -- Build and Scan Your Own Docker Image

## Objective

Create a small Python application, package it into a Docker image and
scan the image with Trivy.

### Step 1: Create the project

Create a directory named `myapp` with these files:

``` text
myapp/
├── app.py
├── requirements.txt
└── Dockerfile
```

### Step 2: Create the Python application

Create `app.py`:

``` python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from my application!"

app.run(host="0.0.0.0", port=5000)
```

### Step 3: Add application dependencies

Create `requirements.txt`:

``` text
flask==2.2.5
requests==2.31.0
```

This file lists the external Python libraries needed by the application.

### Step 4: Create the Dockerfile

Create a file named `Dockerfile`:

``` dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

### Understand the Dockerfile instructions

  Instruction   Purpose
  ------------- --------------------------------------------------------
  `FROM`        Selects the base image.
  `WORKDIR`     Sets the working directory inside the image.
  `COPY`        Copies files into the image.
  `RUN`         Executes commands during image building.
  `EXPOSE`      Documents the port used by the application.
  `CMD`         Defines the default command when the container starts.

### Step 5: Build the image

Run this command from inside the `myapp` directory:

``` bash
docker build -t myapp:v1 .
```

Understand the options:

-   `-t`: Assigns a name and tag to the image.
-   `myapp:v1`: Image name is `myapp`, with tag `v1`.
-   `.`: Uses the current directory as the build context.

Verify:

``` bash
docker images
```

### Step 6: Run the application

``` bash
docker run -d -p 5000:5000 --name myapp-container myapp:v1
```

Understand the options:

  Option           Purpose
  ---------------- ---------------------------------------------
  `-d`             Runs the container in the background.
  `-p 5000:5000`   Maps host port 5000 to container port 5000.
  `--name`         Assigns a name to the container.

Test the application:

``` bash
curl http://localhost:5000
```

Expected response:

``` text
Hello from my application!
```

### Step 7: Scan your custom image

``` bash
trivy image \
  --scanners vuln \
  --pkg-types library \
  --severity HIGH,CRITICAL \
  myapp:v1
```

Generate a JSON report:

``` bash
trivy image \
  --scanners vuln \
  --pkg-types library \
  --severity HIGH,CRITICAL \
  --format json \
  -o myapp-report.json \
  myapp:v1
```

### Step 8: Understand and fix vulnerabilities

If Trivy reports a vulnerable dependency:

1.  Identify the affected package.
2.  Check its installed version.
3.  Check the fixed version suggested by Trivy.
4.  Update the dependency in `requirements.txt`.
5.  Rebuild the Docker image.
6.  Scan the new image again.

For example:

``` bash
docker build -t myapp:v2 .
```

``` bash
trivy image \
  --scanners vuln \
  --pkg-types library \
  --severity HIGH,CRITICAL \
  myapp:v2
```

**Important:** The sample dependency versions are for practicing the
workflow. They are not guaranteed to produce HIGH or CRITICAL findings.
Always check the actual Trivy report.

### Questions

1.  What is a base image?
2.  What is the purpose of `requirements.txt`?
3.  Can an application run successfully even when its image contains
    vulnerabilities?
4.  Why should we rebuild and rescan an image after updating a
    dependency?

------------------------------------------------------------------------

# Demo 3 -- Integrate Trivy with Jenkins

## Objective

Automate Docker image scanning in Jenkins and stop the pipeline when
HIGH or CRITICAL vulnerabilities are detected.

## Pipeline workflow

``` text
Source Code
    |
    v
Jenkins Checkout
    |
    v
Build Docker Image
    |
    v
Generate Trivy Report
    |
    v
Trivy Security Gate
    |
    +---- No matching findings ----> Deploy
    |
    +---- HIGH / CRITICAL found ---> Pipeline Failure
```

### Step 1: Check Jenkins prerequisites

Before running the pipeline, confirm:

-   Jenkins is running.
-   Docker is installed on the Jenkins agent.
-   Trivy is installed on the Jenkins agent.
-   The Jenkins user can execute Docker commands.
-   The project repository contains the application files and
    Dockerfile.

**Note:** If your pipeline runs on a separate Jenkins agent, install and
configure Docker and Trivy on that agent. Installing them only on the
Jenkins controller is not sufficient.

### Step 2: Add a Jenkinsfile

Create a file named `Jenkinsfile` in the root of your project:

``` groovy
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t myapp:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Generate Trivy Report') {
            steps {
                sh '''
                trivy image \
                  --scanners vuln \
                  --pkg-types library \
                  --severity HIGH,CRITICAL \
                  --format json \
                  --exit-code 0 \
                  -o trivy-report.json \
                  myapp:${BUILD_NUMBER}
                '''
            }
        }

        stage('Trivy Security Gate') {
            steps {
                sh '''
                trivy image \
                  --scanners vuln \
                  --pkg-types library \
                  --severity HIGH,CRITICAL \
                  --exit-code 1 \
                  myapp:${BUILD_NUMBER}
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Image passed security scanning!'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'trivy-report.json',
                             allowEmptyArchive: true
        }
    }
}
```

### Step 3: Understand the important Jenkins and Trivy options

  -----------------------------------------------------------------------
  Code or option                      Purpose
  ----------------------------------- -----------------------------------
  `pipeline`                          Defines the Jenkins pipeline.

  `agent any`                         Allows Jenkins to use any available
                                      agent.

  `stages`                            Groups the pipeline stages.

  `stage()`                           Defines an individual stage.

  `steps`                             Contains commands to execute.

  `sh`                                Runs shell commands on the agent.

  `BUILD_NUMBER`                      Jenkins variable containing the
                                      current build number.

  `post`                              Defines actions after pipeline
                                      execution.

  `always`                            Runs the specified post action
                                      regardless of the result.

  `archiveArtifacts`                  Saves the report as a Jenkins build
                                      artifact.
  -----------------------------------------------------------------------

### Step 4: Understand `--exit-code`

This is the most important Trivy option in the Jenkins demonstration.

``` bash
trivy image \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  myapp:v1
```

By default, Trivy can report vulnerabilities without failing the
command.

When we specify `--exit-code 1`, Trivy returns exit code `1` if it finds
vulnerabilities matching the selected severity.

  Scan result                        Exit code Jenkins result
  -------------------------------- ----------- ----------------
  No matching vulnerabilities                0 Success
  HIGH vulnerabilities found                 1 Failure
  CRITICAL vulnerabilities found             1 Failure

### Why do we use `--exit-code 0` in the report stage?

In the report-generation stage, we want to save the JSON report without
stopping the pipeline because of vulnerability findings.

Then, in the security-gate stage, we use `--exit-code 1` to enforce our
security policy.

This gives us two things:

1.  A JSON report saved as a Jenkins artifact.
2.  A security gate that can stop the pipeline.

### Step 5: Test both pipeline outcomes

**Scenario A -- Successful pipeline**

1.  Build the Docker image.
2.  Scan the image.
3.  No HIGH or CRITICAL library vulnerabilities are found.
4.  Trivy returns exit code `0`.
5.  Jenkins proceeds to the Deploy stage.

**Scenario B -- Failed pipeline**

1.  Introduce a dependency version with a known HIGH or CRITICAL
    vulnerability.
2.  Rebuild the Docker image.
3.  Run Jenkins again.
4.  Trivy detects the vulnerability.
5.  Trivy returns exit code `1`.
6.  Jenkins marks the security-gate stage as failed.
7.  The Deploy stage is skipped.

> Do not assume that every older package version contains a particular
> vulnerability. Verify the findings using Trivy before selecting a
> dependency for this demonstration.

------------------------------------------------------------------------

# Trivy Command Reference

  -----------------------------------------------------------------------
  Command or flag                     Purpose
  ----------------------------------- -----------------------------------
  `trivy image IMAGE`                 Scan a Docker image.

  `--scanners vuln`                   Run vulnerability scanning.

  `--pkg-types library`               Scan application libraries.

  `--pkg-types os`                    Scan OS packages.

  `--severity HIGH,CRITICAL`          Select HIGH and CRITICAL findings.

  `--format table`                    Display a terminal table.

  `--format json`                     Generate JSON output.

  `--format sarif`                    Generate SARIF output.

  `-o report.json`                    Save the report to a file.

  `--exit-code 1`                     Return exit code 1 when matching
                                      vulnerabilities are found.

  `--exit-code 0`                     Return exit code 0 even when
                                      matching findings exist.

  `--ignore-unfixed`                  Ignore vulnerabilities without a
                                      known fix.

  `--skip-db-update`                  Skip updating the vulnerability
                                      database.
  -----------------------------------------------------------------------

## Important concepts

-   **Vulnerability:** A security weakness in a software package.
-   **Severity:** The risk level of a vulnerability, such as LOW,
    MEDIUM, HIGH or CRITICAL.
-   **Base image:** The starting image used to build another Docker
    image.
-   **Application dependency:** An external library required by an
    application.
-   **Remediation:** The process of fixing or reducing a security issue.
-   **Security gate:** A pipeline condition that blocks further
    execution when a security rule is violated.

------------------------------------------------------------------------

# Student Practice Tasks

Complete these tasks after the demonstrations.

-   [ ] Pull and scan the Nginx image.
-   [ ] Pull and scan the Python image.
-   [ ] Scan only application libraries.
-   [ ] Filter HIGH and CRITICAL vulnerabilities.
-   [ ] Generate a JSON report.
-   [ ] Generate a SARIF report.
-   [ ] Create the Python application and Dockerfile.
-   [ ] Build and run your own Docker image.
-   [ ] Scan your custom Docker image.
-   [ ] Create a Jenkins pipeline with Trivy integration.
-   [ ] Demonstrate a successful pipeline.
-   [ ] Demonstrate a failed pipeline using a verified vulnerable
    dependency.

## Final Challenge

Build your own Docker image and integrate Trivy into Jenkins.

Your pipeline must:

1.  Build the Docker image.
2.  Scan the image using Trivy.
3.  Generate a JSON vulnerability report.
4.  Fail when HIGH or CRITICAL vulnerabilities are detected.
5.  Execute the deployment stage only when the security scan passes.

**Expected result:** A working Jenkins pipeline that automatically
checks Docker images for vulnerabilities before deployment.
