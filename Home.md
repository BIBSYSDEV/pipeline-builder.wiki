# Authority registry infrastructure
## Manage Amazon CloudFormation Stacks automatically through Github's Pull Requests.

### Features:
 Given:
 1. A project with a structure defined by a *CloudFormation* template
 2. A *Github* repository containing the code

Then `authority-registry-infrastructure` can do the following:

* **Create/Destroy a CloudFormation stack for any branch in Github** by running the tool locally at the user's computer
*  **Create/Destroy a CloudFormation stack for any branch in Github** by using a dedicated **RestAPI** 
* **Create a CloudFormation stack automatically** when a new **Pull Request** is opened
    * Each stack is independent from any other stack
* Delete a CloudFormation stack when a new Pull Request is closed


