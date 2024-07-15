# Example AWS Lambda Page Checker with Notification Service
This app uses the AWS Lamba serverless service to run Chrome on Selenium to periodically check a website. If the monitored portion of the website changes, then the Lambda application sends a notification to the distribution list.

## Prerequisites
1. Local installs of
    1. Python 3.12+
    2. [AWS CLI](https://aws.amazon.com/cli/) (`brew install awscli` for MacOS)
    3. [AWS CDKv2](https://docs.aws.amazon.com/cdk/v2/guide/home.html) (`brew install aws-cdk`)
    4. Docker (`brew install docker`)
2. A AWS account
3. A Github account

### Lambda Setup
We will be containerise the application and include the web browser (Chrome). We will need to include a driver (ChromeDriver) to enable Chrome and Selenium to talk to each other. We will use Docker to install these dependencies (see `/src/Dockerfile`). The script `/src/chrome-install.sh` selects the latest stable version of Chrome and ChromeDriver and downloads them. The function `initialise_driver()` in `/src/main.py` contains the arguments to run Chrome inside a container as efficiently as possible. The `binary_location` and `executable_path` options point to where Chrome and ChromeDriver were installed by the script.

### Infrastructure
This is very simple with a Lambda function and an API Gateway to access the Lambda from anywhere.

The infrastructure is created using AWS CDK. All infrastructure code is in `/infra/`. All the infrastructure is in `/infra/lib/infra-stack.ts` which is constructed from the default `infra/bin/infra.ts` file.

The following code creates the Lambda function.
```ts
    const lambdaFunction = new DockerImageFunction(this, `${props.pascalCaseFullName}SeleniumLambda`, {
      code: DockerImageCode.fromImageAsset("../src"),
      timeout: Duration.seconds(40),
      functionName: `${props.fullName}-function`,
      memorySize: 512,
      logRetention: RetentionDays.ONE_WEEK
    });
```
The `DockerImageFunction` construct is used. Note that the code is referenced from an asset `fromImageAsset("../src")`. In the documents, AWS specifies that this creates an ECR image, which is limited to 500MB in the AWS free tier. The rest of the code in `/infra/lib/infra-stack.ts` adds a API Gateway along with an API key to enhance security.

## Steps
### 1. Set-up AWS CLI and CDK
#### 1.1 Create AWS Group and Role for code deployment from local machine to AWS
*Note: Not recommended best practice*  
We will create a role, then use the role's access keys to allow code to be deployed to AWS.
1. IAM > User groups > Create group
2. Enter group name e.g., `dev-admin-lambda-group`
3. Attach required policies: `AWSCloudFormationFullAccess`
4. Create group
5. IAM > Users > Create user
6. Enter user name e.g. `dev-admin-lambda-user-01`
7. Add user to group e.g., `dev-admin-lambda-group`
8. Create user
9. Select created user e.g. `dev-admin-lambda-user-01`
10. Go to `Security credentials`
11. Add a access key
12. Select `Command Line Interface (CLI)`
13. Create access key
14. Download or copy the access key

#### 1.2 Set up AWS CLI with accss key created above
1. Check aws cli is installed e.g., `> aws --version`
2. Can then use `> aws configure` to add access key information. If first time running, then it will prompt for the access key ID and secret key. Also add default region and output format e.g., `us-east-2` and `json`.
3. Alternative is to edit the `config` and `credentials` files in `~/.aws`. For user `default` the `config` file would look like
```
[default]
region = us-east-2
output = json

```
and for the `credentials` file
```
[default]
aws_access_key_id = <big secret>
aws_secret_access_key = <even bigger secret>

```
Possible to change the user name from `default` to something else (e.g., `dev1`) in the `config` file `[profile dev1]` and `credential` file `[dev1]`, then select user when running `aws <command> --profile dev1`

### 2. Deploy Using GitHub Actions
We will use GitHub Actions for a straightforward deployment process. A AWS role will be assumed to deploy securely. The GitHub workflow is in `.github/workflows/deploy.yml`. We will use OpenID Connect (OIDC) for authentication so we do not need to store long-lived AWS credentials in GitHub.

**OIDC Architecture**
| Cloud Provider | <-- JSON Web Token / Cloud Role ID -- | GitHub Actions Workflow|
| :----: | :----: | :----: |
| OIDC Trust |    |  &#124;  |
| Resources | -- Access Token -- > | GitHub OIDC Provider |
| Role |    |    |





### 1. Prepare the Python script with Selenium, Chromium, and Chrome Driver dependencies
See `/src/main.py`

### 2. 

### 4. Ensure correct roles and permissions in your AWS Account
Create a new AWS Lambda function using the `Author from scratch` option. When the function is create, a role can also be created. Ensure `SecretsManagerReadWrite` is attached to the role after setting up the function.

### 5. Upload the code prepared in step 1 to AWS Lambda as a function

### 6. Upload the zip files prepared in steps 2 and 3 as layers for the Lambda function

### 7. Add a built-in layer to gain access to the secret manager (used for retrieving credentials)

### 8. Configure the AWS Event Bridge Scheduler to trigger the Lambda function at fixed intervals

### 9. Monitor the application

### 10. Troubleshoot and fine-tune the application


## References
1. https://www.nitorinfotech.com/blog/selenium-webdriver-with-chrome-in-aws-lambda-a-comprehensive-guide/
2. https://medium.com/@kroeze.wb/running-selenium-in-aws-lambda-806c7e88ec64
3. https://github.com/wbytedev/wbyte-selenium-lambda
