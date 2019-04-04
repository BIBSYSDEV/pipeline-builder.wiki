# Project structure
Pipeline Builder has some minimal requirements regarding the projects that deploys. It assumes that the projects have the following:
1. A CloudFormation template with the following properties:
    1. The filename is  `template.yml` 
    2. The template defines the following parameters: "ProjectId","Stage","Branch","CodeBucket","InitFunctionName", and "DestroyFunctionName". All of them are of type `String`.
    3. An `AWS::Serverless::Function` or an `AWS::Lambda::Function`` with the property `FunctionName` equal to the value of the parameter `InitFunctionName`.
    4. An `AWS::Serverless::Function` or an `AWS::Lambda::Function`` with the property `FunctionName` equal to the value of the parameter `DestroyFunctionName`.



2. A `buildspec.yml` file that 

   1. includes somewhere the following command: 
       `aws cloudformation package --template template.yml --s3-bucket $S3_BUCKET --output-template template-export.yml`

   2. Includes in its exports a file with the name `template-export.yml`

3. A `testspec.yml` file that contains the commands for the end-to-end testing. The `testspec.yml` file does not need to do anything or return anything

