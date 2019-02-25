# Ad-hoc execution using the java executable.

* Assumptions:
    1. You have an AWS account.
    2. You have installed the [AWS CLI client](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-  welcome.html)
    3. You have configured the AWS CLI client to the account you want to build the application.
    4. You have a project in Github that
        a. Has a CloudFormation template
        b. Has a (possibly empty) CodeBuild specification

Steps:
    1. Clone the project locally
    2. [Build the code](https://github.com/BIBSYSDEV/authority-registry-infrastructure/wiki/Build-the-code) 
    3. Run the code using command `python run.py <owner> <repository> <branch> <action>` where
        a. *owner* is the Github account name
        b. *repository* is the name of the repository you want to deploy
        c. *branch* is the branch you want to deploy
        d. *action* is one of `create` or `delete` 

