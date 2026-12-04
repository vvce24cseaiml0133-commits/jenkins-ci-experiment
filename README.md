# Simple Calculator Jenkins Pipeline

A small Maven Java project for demonstrating a Jenkins CI pipeline.

## Requirements
- JDK 17 or later
- Git
- Apache Maven 3.10.2 or later
- Jenkins with Pipeline and Git plugins

## Run locally on Windows
Open Command Prompt in this project folder and run:

```cmd
mvn clean package
```

The JUnit test report is generated under:
`target/surefire-reports/`

## Jenkins
Create a Pipeline job configured to use this repository from SCM, set the branch to `*/main`, and set Script Path to `Jenkinsfile`.

The Jenkinsfile uses Windows `bat` commands. If your Jenkins agent runs on Linux, change `bat` to `sh`.
