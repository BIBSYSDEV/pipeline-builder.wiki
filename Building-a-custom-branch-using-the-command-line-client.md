# Building a custom branch using the command line client

## Requirements:
 1. You have cloned the code locally
 2. You have [built](https://github.com/BIBSYSDEV/pipeline-builder/wiki/Build-the-code) the code.
 3. You have installed [aws cli](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html).
 4. You have installed python 2.7 or higher

Steps: 
  1. Navigate to the folder you have cloned and built the code.
  2. Run the following command: 

    python run.py <github_owner> <github_repository> <branch> {create|delete} <aws_region>
where:
    github_owner: The github account that owns the repository
    github_repository: The name of the repository
    branch: The branch we want to deploy
    aws_region: The AWS region we want to deploy our application in
    create:  Creates a stack
    delete:  Deletes a stack

Example: 
    
    python run.py BIBSYSDEB pipeline_builder master create eu-west-1
 
 

  