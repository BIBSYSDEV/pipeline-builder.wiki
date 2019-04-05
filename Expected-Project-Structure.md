The  Pipeline Builder has some minimal requirements regarding the projects that deploys. It requires the existence of certain files, and it requires the existence of specific content in some of these files.
# Required files
 Pipline Builder requires 3 files: 
1. A CloudFormation template with name `template.yml`
   * This file defines the resources that the project is going to use.
2. A CodeBuild buildspec file with name `buildspec.yml`
   * This file defines the commands that are going to be run during the CodeBuild phase
3. A CodeBuild buildspec file with name `testspec.yml`
   * This file defines the commands that need to be executed for running end-to-end tests.


## Requirements for the `template.yml` file.

### Requirement 1.A : Template Parameters
The template file needs to have the following parameters:

    Parameters:
      ProjectId:
       Type: String
       Description: Automatically generated ProjectId based on repository and branch
     Stage:
      Type: String
      Description: Deployment stage. Either TEST or FINAL
     Branch:
      Type: String
      Description: The Git branch
     CodeBucket:
      Type: String
      Description: Automatically generated bucket where the code is stored
     InitFunctionName:
      Type: String
      Description: Automatically generated name for the initialization function
     DestroyFunctionName:
      Type:  String
      Description: Automatically generated name for the destroy function 
      

Pipeline Builder has some minimal requirements regarding the projects that deploys. It assumes that the projects have the following:
1. A CloudFormation template with the following properties:
    1. The filename is  `template.yml` 
    2. The template defines the following parameters: "ProjectId","Stage","Branch","CodeBucket","InitFunctionName", and "DestroyFunctionName". All of them are of type `String`.
    3. An `AWS::Serverless::Function` or an `AWS::Lambda::Function` with the property `FunctionName` equal to the value of the parameter `InitFunctionName`.
    4. An `AWS::Serverless::Function` or an `AWS::Lambda::Function` with the property `FunctionName` equal to the value of the parameter `DestroyFunctionName`.



2. A `buildspec.yml` file that 

   1. includes somewhere the following command: 
       `aws cloudformation package --template template.yml --s3-bucket $S3_BUCKET --output-template template-export.yml`

   2. Includes in its exports a file with the name `template-export.yml`

3. A `testspec.yml` file that contains the commands for the end-to-end testing. The `testspec.yml` file does not need to do anything or return anything

