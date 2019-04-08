# Deploying  a sample project in AWS Code Pipeline from your PC.

## Requirements:
1. You have an AWS account
2. You have installed and [configured](https://github.com/BIBSYSDEV/pipeline-builder/wiki/Configure-your-AWS-account) the AWS CLI client
3. You have acceess to the [example project](https://github.com/BIBSYSDEV/pipeline-builder-sample-projects).
    * If you do not belong to the BIBSYSDEV group, you can **fork** the project

***
In the following, we will assume that we will be using the original sample project. If you have forked it, then you should replace the occurences of "BIBSYSDEV" with the correct account name.

***

## Procedure steps:
1. Navigate to your AWS account
    * Add an API key for reading from github as described [here](https://github.com/BIBSYSDEV/authority-registry-infrastructure/wiki/Required-API-Keys)
1. Clone the Pipeline Builder locally to a folder (e.g `pipeline-builder`)
2. [Build](https://github.com/BIBSYSDEV/pipeline-builder/wiki/Build-the-code) the project.
3. Run the following command:
    `python run.py BIBSYSDEV pipeline-builder-sample-projects master create <awsRegion> `
     
   where:  awsRegion: an AWS region, such as eu-west-1.
4. In AWS CloudFormation you should be able to see the stack that will build the pipeline. 
5. After the pipeline stack has been created, go to CodePipelines and select the newly created pipeline
6. After completion of the test or the final stage (or any other time) run the following command:
      `python run.py BIBSYSDEV pipeline-builder-sample-projects master delete <awsRegion> `
7. In CloudFormation you can watch the generated stacks being deleted



## Notes:

* The command run.py takes the following arguments:
     1. Github owner account
     2. Repository name
     3. The branch we want to deploy
     4.  "create" or "delete"
     5.  AWS Region.



