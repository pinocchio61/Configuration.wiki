
> Configuration management is the art of identifying, organizing, and controlling modifications to the software being built by a programming team. The goal is to maximize productivity by minimizing mistakes.
(Software Engineering - A Practitioner's Approach)

# Change Identification and Control
## Tools
We use JIRA to manage the lifecycle of a specific change.
## Process
See [CM Process](https://drive.google.com/file/d/1cTbtPpQnliOUVCUKy91B6Q_L0Ckg39fd/view?usp=sharing)
![](https://raw.githubusercontent.com/wiki/pinocchio61/Configuration/images/CMProcess.png)
1. Identify change: _requirements_, _technical/architecture_, management
2. Classify the change into three categories:
    1. C1: Local functionality change or hotfix
    2. C2: Global functionality change across many parts of the system
    3. C3: Design change noticeable by the users/clients
2. Control change: _requirements_ and _technical/architecture_ are already handled by the *Scrum* process with functional user stories and spike user stories. For other changes, put them into the *Change Requests* Epic.
    * Record an issue in *Change Requests* if necessary
    * Put the issue into the *To Do* in the Board
    * Assign the issue to a developer
    * Move the issue to *In Process* by the developer
    * Run an *Impact Analysis* and evaluate the change based on C1/C2/C3
3. Implement change: 
    * If needed, implement the change and move the issue to *Ready to review*
    * Or, move the issue to *Drop*
4. Report change:
    * Share with the team(C1/C2) or clients(C3) about the implementation

# Version Control
## Tools
We use git and github to manage our repositories. 

## Process
See [GitFlow](https://drive.google.com/file/d/1GUx6Hx_MhdA1VbTbZrPRAgRWSf692m35/view?usp=sharing).

![](https://raw.githubusercontent.com/wiki/pinocchio61/Configuration/images/PinocchioGitflow.png)

1. Naming: 
    * feature branches: **feature-something**
    * hotfix branches: **hotfix-something**
2. Commit message:
    * [Category]Description
    * Category can be one of: Add, Remove, Update
    * Example: [Add]Token generator
