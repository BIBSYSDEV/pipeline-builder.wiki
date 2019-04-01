# Scope (or Before you begin)
 This tool needs to be deployed in the AWS account that you aim to build your project. It cannot be used for projects in different accounts.
# Requirements:
1.  An AWS account where your project will be deployed.
2.  You have installed the [AWS CLI client](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
3.  You have configured the AWS CLI client to the account you want to build the application.
4.  You have a project in Github that has
    1. a CloudFormation template
    2. a (possibly empty) CodeBuild specification
5. You have forked the project in your Github domain (This is not necessary if you already have access to the BIBSYSDEV Github domain).

# Deployment in AWS 

## Requirements
 1. A Github account.
 2. A Swaggerhub account.
 3. [Set up API keys](https://github.com/BIBSYSDEV/authority-registry-infrastructure/wiki/Required-API-Keys) 
 4. [Set up Parameters](https://github.com/BIBSYSDEV/authority-registry-infrastructure/wiki/Setting-up-parameters)

## Procedure steps
1. Clone the **forked** project locally
2. [Build the code](https://github.com/BIBSYSDEV/authority-registry-infrastructure/wiki/Build-the-code) 
3. Run the code using the command `python run.py <owner> <repository> <branch> <action> <awsRegion> [debug]` where
    1. *owner* is the Github account name
    2. *repository* is the name of the repository you want to deploy
    3. *branch* is the branch you want to deploy
    4. *action* is one of `create` or `delete`
    5. *awsRegion* is the region of the project.
    6. add "debug" if you want to debug the application with a remote (java) debugger



  

         


