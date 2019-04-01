# Required parametes
For deploying the service we need to store in AWS `System Manager` the following parameters:
 * `INFRASTRUCTURE_URL` : The URL from which our service will be available. e.g. 
 * `HOSTED_ZONE_NAME`   : The name of the Route53 hosted Zone  
 * `SWAGGER_API_OWNER`  : SwaggerHub username or organization name
 * `INFRASTRUCTURE_SWAGGER_API_ID` : SwaggerHub API id 
 * `INFRASTRUCTURE-CERTIFICATE-ARN`: The ARN of a certificate stored in `Certificate Manager`



## Important!
You should not edit a parameter, because each edit generates a new version of the parameter. The service looks only at the first version of each parameter. If you want to change the value of a parameter you have to **delete and re-create** the parameter
