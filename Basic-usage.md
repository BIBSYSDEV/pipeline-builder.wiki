# Ad-hoc execution using the Java executable.

* Requirements:
    1. An AWS account where your project will be deployed.
    2. You have installed the [AWS CLI client](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-  welcome.html)
    3. You have configured the AWS CLI client to the account you want to build the application.
    4. You have a project in Github that
        1. has a CloudFormation template
        2. has a (possibly empty) CodeBuild specification

* Steps:
    1. Clone the project locally
    2. [Build the code](https://github.com/BIBSYSDEV/authority-registry-infrastructure/wiki/Build-the-code) 
    3. Store the following secrets in Secret Manager:
        1. 
    3. Run the code using command `python run.py <owner> <repository> <branch> <action>` where
        1. *owner* is the Github account name
        2. *repository* is the name of the repository you want to deploy
        3. *branch* is the branch you want to deploy
        4. *action* is one of `create` or `delete`
  
# Ad-hoc execution using the REST-API

* Requirements:
   1. An AWS account where your code will be deployed.
   2. A SwaggerHub account.


* Steps
    1. In Github:
        1. Navigate from your account to Settings->Developer Settings-> Personal Access Tokens. 
        2. Create a token and store it temporarily in clipboard 
    2. In AWS SecretsManager create a new Secret of the type `Other type of secrets`
        1. Name the Secret `github`
        2. Add two key-value value entries:
            1. `read_from_github:<Personal Access Tokken>`
            2. `github_webhook_authorization: <arbitrary string>` 
                * `githbub_web_hook_authorization` is used by Github to operate new stacks

         


