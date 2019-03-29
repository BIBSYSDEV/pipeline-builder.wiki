# Scope (or Before you begin)
 This tool needs to be deployed in the AWS account that you aim to build your project. It cannot be used for projects in different accounts.
# Requirements:
1.  An AWS account where your project will be deployed.
2.  You have installed the [AWS CLI client](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
3.  You have configured the AWS CLI client to the account you want to build the application.
4.  You have a project in Github that has
    1. a CloudFormation template
    2. a (possibly empty) CodeBuild specification
5. You have cloned the project in your Github domain (This is not necessary if you already have access to the BIBSYSDEV Github domain).

## Required API keys:
The service allows integration with Github and it creates a REST documentation page in SwaggerHub. Therefore we need to store in AWS 4 API keys.
1. An API-key to read from Github.
2. An API-key that will allow Github to send requests to AWS (Github webhook).
3. An API-key for the REST-API of the service that allows arbitrary creations and deletions of AWS stacks.
4. An API-key to read from and write to SwaggerHub.

All API-keys are stores as Secrets in SecretsManager. All Secrets are of the type `Other type of secrets` and are stored as key-value pairs

### Github keys
We need to store two keys for Github. One for reading from Github, and one for enabling Github to send requests to our service.
#### Reading from Github
1. In your Github account page, navigate to  Account Settings -> Developer Settings -> Personal access tokens  and create an API-key
2. Create a new Secret with name `infrastructure`
3. Store a new key-value pair with key `read_from_github` and value the the generated github key.

#### API-key for Github webhook
1. Go to the previously generated Secret `infrastructure`
2. Add a new key-value pair with key `github_webhook_authorization` and as a value an arbitrary String.

### SwaggerHub Key
1. Create an API-key for your SwaggerHub account 
2. Navigate to the secret with name `infrastructure`
3. Store a new key-value pair with key  `swaggerapikey` and value the SwaggerHub generated key

### REST-service key
1. Navigate to the secret with name "infrastructure"
2. Store a new key-value pair with key "buildbranch" and value and arbitrary string. 

# Deployment in AWS 
## Requirements
 1. A Github account.
 2. A Swaggerhub account.
 3. Store in `SecretsManager` an API key for reading from Github  as described above in the section "Reading from Github"
 4. Store in `SecretsManager` an API key for reading to and writing to Swaggerhub as described above in the section "SwaggerHub Key"

## Procedure steps
1. Clone the project locally
2. [Build the code](https://github.com/BIBSYSDEV/authority-registry-infrastructure/wiki/Build-the-code) 
3. Run the code using the command `python run.py <owner> <repository> <branch> <action> <awsRegion> [debug]` where
    1. *owner* is the Github account name
    2. *repository* is the name of the repository you want to deploy
    3. *branch* is the branch you want to deploy
    4. *action* is one of `create` or `delete`
    5. *awsRegion* is the region of the project.
    6. add "debug" if you want to debug the application with a remote (java) debugger



  

         


