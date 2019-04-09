* **ProjectId** : An automatically generated project id based on the repository name and the branch
* **Branch** : The branch that is begin deployed
* **Stage** : TEST or FINAL. The production phase is the FINAL stage of the master branch. One can have a FINAL stage for other branches, such as develop
* **CodeBucket** :   The S3 bucket that contains the code and build artifacts
* **InitFunctionName** : The name of the function that initializes the stack
* **DestroyFunctionName** : The name of the function that de-initializes the stack before deletion
