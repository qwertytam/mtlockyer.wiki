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

### Development Environment
use `python -m pip install 'boto3-stubs[s3,ec2]'` to install type hints for the boto3 package.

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
We will use the AWS IIC (IAM Identity Center) with SSO (Single Sign On) on the local machine for AWS CLI.
1. IIC > Create instance
2. IIC > Permission sets > Create permission set
3. Attach the following inline policy. *Note: In theory this is the set of minimum permissions necessary, but requires validation*
```json
{
    "Statement": [
        {
            "Action": [
                "cloudformation:DescribeStackEvents",
                "cloudformation:DeleteStack",
                "cloudformation:CreateChangeSet",
                "cloudformation:DescribeChangeSet",
                "cloudformation:ExecuteChangeSet",
                "cloudformation:DescribeStacks",
                "cloudformation:GetTemplate"
            ],
            "Effect": "Allow",
            "Resource": [
                "arn:aws:cloudformation:*:{account number}:stack/CDKToolkit/*"
            ]
        },
        {
            "Action": [
                "iam:GetRole",
                "iam:UntagRole",
                "iam:GetPolicy",
                "iam:TagRole",
                "iam:CreateRole",
                "iam:DeleteRole",
                "iam:AttachRolePolicy",
                "iam:PutRolePolicy",
                "iam:TagPolicy",
                "iam:DetachRolePolicy",
                "iam:DeleteRolePolicy",
                "iam:UntagPolicy",
                "iam:UpdateRole",
                "iam:GetRolePolicy"
            ],
            "Effect": "Allow",
            "Resource": [
                "arn:aws:iam::{account number}:policy/*",
                "arn:aws:iam::{account number}:role/cdk-*"
            ]
        },
        {
            "Action": [
                "s3:PutEncryptionConfiguration",
                "s3:PutBucketPublicAccessBlock",
                "s3:PutBucketPolicy",
                "s3:CreateBucket",
                "s3:DeleteBucketPolicy",
                "s3:DeleteBucket",
                "s3:GetBucketPolicy",
                "s3:PutBucketVersioning"
            ],
            "Effect": "Allow",
            "Resource": [
                "arn:aws:s3:::cdk-*"
            ]
        },
        {
            "Action": [
                "ssm:PutParameter",
                "ssm:DeleteParameter",
                "ssm:GetParameters",
                "ssm:GetParameter"
            ],
            "Effect": "Allow",
            "Resource": [
                "arn:aws:ssm:*:{account number}:parameter/cdk-bootstrap/*"
            ]
        },
        {
            "Action": [
                "ecr:DeleteRepository",
                "ecr:DescribeRepositories",
                "ecr:SetRepositoryPolicy"
            ],
            "Effect": "Allow",
            "Resource": [
                "arn:aws:ecr:*:{account number}:repository/cdk-*"
            ]
        },
        {
            "Action": [
                "ecr:CreateRepository"
            ],
            "Effect": "Allow",
            "Resource": [
                "*"
            ]
        }
    ],
    "Version": "2012-10-17"
}
```
4. Assign the permission set created above to the AWS account
5. IIC > Create group
6. IIC > Create user
7. Assign the user to group created in step 5
8. Activate the user via the email sent from AWS
9. Attach the group created in step 5 to the AWS account
10. Now we need to configure the local environment to use the IIC user we just created, so run `> aws configure sso`
11. Provide the IIC start url (from user activation email), AWS region, and the registration scope
11. During the authentication set up process, select the default output format (e.g. `json`), default AWS region and name for the profile
12. Now, when required specify the user with the profile switch (e.g., `> aws <command> --profile <profile-name>`)
13. Login using `aws sso login --profile <profile-name>`

*Note: Not recommended best practice*  
We will create a role, then use the role's access keys to allow code to be deployed to AWS.
1. IAM > User groups > Create group
2. Enter group name e.g., `dev-admin-lambda-group`
3. Attach required policies:
* `AmazonEC2ContainerRegistryFullAccess`
* `AmazonS3FullAccess`
* `AmazonSSMFullAccess`
* `AWSCloudFormationFullAccess`
* `IAMFullAccess`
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

#### 2.1 Create a role in AWS
Using the AWS Management Console we will create a IAM role.
1. IAM > Roles > Create role
2. Select `Web identity`
3. For `Identity provider`, select `token.actions.githubusercontent.com`
4. For `Audience` select `sts.amazonaws.com`
5. For `GitHub organization` enter your GitHub organization or username
6. Enter `GitHub repository` and `GitHub branch` information for additional security
7. Attach required policies: `AWSCloudFormationFullAccess`
8. Give the role a name e.g., `dev-github-odic-deploy-role-01`

#### 2.2. GitHub Action Workflow
We will use the [AWS developed GitHub action for OIDC](https://github.com/aws-actions/configure-aws-credentials).
1. Add the role ARN to a GitHub secret (GitHub > Repo > Settings > Secrets and variables > Actions > Repository secrets) (could be a variable as well) `AWS_ASSUME_ROLE_ARN` from the role we just created e.g., `dev-github-odic-deploy-role-01`
2. Also add the desired region to a GitHub secret (also could be a variable) to `AWS_REGION`
3. This should now run the workflow, see `.github/workflows/deploy.yml`. Note the call to get environment variables should align with how we've stored them e.g., `secrets` uses the call `${{ secrets.NAME }}` and variables uses`${{ vars.NAME }}`
4. *Optional: Enable GitHub Actions debugging* Add the following secrets or variables `ACTIONS_RUNNER_DEBUG` to `true` and `ACTIONS_STEP_DEBUG` to `true`

### 3. Deploy AWS Infrastructure
#### 3.1. Run AWS CDK bootstrap
```
> cdk bootstrap aws://<AWS Account Number>/<AWS Region> --profile <local profile>
```
for example
```
> cdk bootstrap aws://123456789012/us-east-2 --profile dev1
```
#### 3.2. Push change to `main` repo branch to trigger GitHub workflow action
Alternatively can manually trigger workflow

### 4. Lambda Application and SNS Setup
*Note: Some of this should be able to be set up via AWS CDK*
#### 4.1 Set Up AWS Simple Notification Service to send emails
1. First create the topic: SNS > Topics > Create topic
2. Select a priority and topic name e.g., `aws-sns-topic-std`, then create the topic
3. Now need to add a subscription: SNS > Subscriptions > Create subscription
4. Select the topic ARN e.g., `arn:aws:sns:<region>:<account-number>:aws-sns-topic-std`
5. Select `Email` protocol and enter the email address into the Endpoint, then Create subscription

#### 4.2 Set Up AWS Event Bridge Scheduler to invoke Lambda function
We will use the Event Bridge scheduler to invoke the Lambda function on a set time interval
1. Amazon EventBridge > Schedules > Create schedule
2. Enter schedule name
3. Select `Recurring schedule` along with the desired interval, then press Next
4. Select `AWS Lambda Invoke` and the Lambda function from the drop down menu
5. For Payload, enter in the form similar to:
```json
{"key": "value", "key": "value"}
```
6. For debugging purposes, use a Amazon SQS queue as a DLQ
7. Under permissions, select existing role, and select the Lambda execution role that has been created as part of the infrastructure deployment process

#### 4.3 Ensure Lambda Execution role has required permissions
1. Go to Lambda > Functions > <function name> > Configuration > Permissions and click on the Role name
2. This will open up the role in IAM. No need to attach the required policies
* `AmazonEventBridgeScheduleFullAccess`
* `AmazonS3FullAccess`
* `AmazonS3ObjectLambdaExecutionRolePolicy`
* `AmazonSQSFullAccess`
* `aws-sns-publish-only` --> see below, using the SNS topic ARN from earlier e.g., `arn:aws:sns:<region>:<account-number>:aws-sns-topic-std`
* `AWSLambdaBasicExecutionRole`
* `AWSLambdaRole`
* `AWSLambdaSQSQueueExecutionRole`
* `testing-event-bridge-schedule` --> see below

**`aws-sns-publish-only`**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "sns:Publish",
            "Resource": "arn:aws:sns:<region>:<account-number>:<topic-name>"
        }
    ]
}
```

**`testing-event-bridge-schedule`**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "scheduler:ListTagsForResource",
                "scheduler:GetSchedule",
                "scheduler:GetScheduleGroup"
            ],
            "Resource": [
                "arn:aws:scheduler:*:<account-number>:<schedule-group>/*",
                "arn:aws:scheduler:*:<account-number>:<schedule>/*/*"
            ]
        }
    ]
}
```

3. Edit trust policy to allow Event Bridge Scheduler to invoke function
4. IAM > Roles > <lambda-function-execution-role-name> > Edit trust policy
5. Add
```json
		{
			"Sid": "Event Bridge Scheduler",
			"Effect": "Allow",
			"Principal": {
				"Service": "scheduler.amazonaws.com"
			},
			"Action": "sts:AssumeRole"
		}
```

#### 4.4 Storing Secrets Using AWS Secrets Manager
1. AWS Secrets Manager > Store a new secret
2. Add `key: value` pairs e.g. `pw: pw123`
3. Add secret name
4. Add permission to Lambda function execution role
5. IAM > Policies > Create policy
6. If using `Visual` for policy editor, select `Secrets Manager` from drop down menu
7. Select Read > `GetSecretValue`
8. Add secret ARN for additional security
9. Add policy name e.g, `get-secret-policy` then create policy
10. IAM > Roles > <lambda-function-execution-role-name> > Permissions > Add permissions > Attach policies
11. Add policy created in step 9 e.g. `get-secret-policy`

### 5. Monitoring and Debugging
#### 5.1. Review event bridge error messages in the SQS DLQ
1. Amazon SQS > Queues > <queue-name> > Send and receive messages
2. Poll for messages

#### 5.2. Review CloudWatch for logging messages
1. CloudWatch > Log groups > <log group name> > Log stream

## References
1. https://medium.com/@kroeze.wb/running-selenium-in-aws-lambda-806c7e88ec64
2. https://github.com/wbytedev/wbyte-selenium-lambda
3. https://medium.com/@kroeze.wb/secure-github-deployments-to-aws-with-oidc-aa4203a523cc
4. https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/enabling-debug-logging
5. https://github.com/awsdocs/aws-doc-sdk-examples/blob/main/python/example_code/secretsmanager/get_secret_value.py
6. https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets_lambda.html
7. https://github.com/awsdocs/aws-doc-sdk-examples/blob/main/python/example_code/s3/s3_basics/object_wrapper.py
8. https://stackoverflow.com/questions/71848231/must-cdk-bootstrapping-be-done-by-a-user-with-admin-access/71923639#71923639
9. https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html
10. https://repost.aws/questions/QUOWc-q2EKQDWindzFRWt2rA/iam-identity-center-already-registered-another-region
11. https://repost.aws/knowledge-center/cloudformation-stack-delete-failed
12. https://awscli.amazonaws.com/v2/documentation/api/latest/reference/sso-admin/delete-instance.html
13. https://awscli.amazonaws.com/v2/documentation/api/latest/reference/sso-admin/index.html#cli-aws-sso-admin
14. https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stack-failure-options.html
15. https://stackoverflow.com/questions/57932734/validationerror-stackarn-aws-cloudformation-stack-is-in-rollback-complete-state
