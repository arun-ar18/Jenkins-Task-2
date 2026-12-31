\# Jenkins Task-2 – GitHub Integration and Automated Build



\## Project Overview



This project demonstrates GitHub integration with Jenkins to automate build execution whenever changes are pushed to a GitHub repository.



\## Technologies Used



\- AWS EC2

\- Ubuntu 24.04 LTS

\- Jenkins 2.580.3

\- Java 21

\- Git and GitHub

\- Shell Scripting



\## Project Objectives



1\. Create and maintain a shell script in GitHub.

2\. Connect the GitHub repository with Jenkins.

3\. Configure automatic build triggering after GitHub commits.

4\. Execute the shell script through Jenkins.

5\. Configure email notifications for build output.



\## Project Structure



```text

Jenkins-Task-2/

├── README.md

├── scripts/

│   └── system-info.sh

└── screenshots/

```



\## Expected Build Output



The Jenkins job will execute the shell script and display:



\- Project name

\- Build status

\- Username

\- Hostname

\- Execution date and time

\- GitHub integration status

\- Build completion message



\## Conclusion



This project demonstrates continuous integration using GitHub and Jenkins, including automated build triggering and email notification configuration.



\## GitHub Repository



Repository URL: To be updated after repository creation.


Webhook automation test - 2026-12-31 11:41:50

## Implementation and Testing Results

### Completed Features
- Created a shell script for Jenkins automation.
- Integrated the GitHub repository with Jenkins.
- Configured GitHub webhook for automatic builds on every push.
- Configured Gmail SMTP in Jenkins.
- Enabled email notifications for successful and failed builds.
- Verified automatic build triggering and Gmail email delivery.

### Screenshots
1. Jenkins successful Build #3
2. GitHub webhook HTTP 200 response
3. Jenkins email notification configuration
4. Jenkins email notification triggers
5. Received Gmail notification

### Final Result
Successfully implemented and tested automated Jenkins builds triggered by GitHub commits, with build notifications delivered through Gmail.

