# Example AWS Lambda Page Checker with Notification Service
This app uses the AWS Lambda server-less service to run Chrome on Selenium to periodically check a website. If the monitored portion of the website changes, then the Lambda application sends a notification to the distribution list.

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
This is very simple with a Lambda function and SNS Topic and Subscription service to send email updates.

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
The `DockerImageFunction` construct is used. Note that the code is referenced from an asset `fromImageAsset("../src")`. In the documents, AWS specifies that this creates an ECR image, which is limited to 500MB in the AWS free tier. 

For the SNS Topic creation, we are passing the email address from a GitHub secret (see below). Also possible to specify in configuration script and pass a AWS Cloud Formation parameter, then reference in the `infra.ts` file using the `CfnParameter` function.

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
3. Add the following secrets that are referenced in the infrastructure code
- Email addresses to send update notifications: `EMAIL_NOTIFICATION`
- AWS Secrets manager ARN (see below): `SECRETS_MGR_ARN`
- AWS S3 bucket name (`S3_BUCKET`) and object key (`S3_OBJECT`)
- Website user name: `SITE_UN`
- AWS account ID: `AWS_ACCOUNT_ID`  
and the following as variables
- `APPLICATION_TAG`
- `APPLICATION_NAME`
4. This should now run the workflow, see `.github/workflows/deploy.yml`. Note the call to get environment variables should align with how we've stored them e.g., `secrets` uses the call `${{ secrets.NAME }}` and variables uses`${{ vars.NAME }}`  
*Optional: Enable GitHub Actions debugging*
5. Add the following secrets or variables `ACTIONS_RUNNER_DEBUG` to `true` and `ACTIONS_STEP_DEBUG` to `true`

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

### 4. Lambda Application Set Up
The infrastructure is set up in the `.ts` files mentioned above. We will store some of the variables in Git

#### 4.1 Storing Secrets Using AWS Secrets Manager
Could do this in GitHub secrets as well, but doing here for separation of secrets
1. AWS Secrets Manager > Store a new secret
2. Add `key: value` pairs e.g. `pw: pw123`
3. Add secret name
4. Add secrets ARN to GitHub secrets as outlined above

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
16. https://github.com/aws-actions/configure-aws-credentials
17. https://bobbyhadz.com/blog/aws-cdk-sns
18. https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_sns-readme.html
19. https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_sns_subscriptions/EmailSubscription.html
20. https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_sns_subscriptions.EmailSubscription.html
21. https://stackoverflow.com/questions/62556055/is-to-possible-to-create-sns-topic-with-multiple-email-recipients-in-cloudformat#62562506
22. https://stackoverflow.com/questions/49933987/aws-sns-subscription-keeps-deleting-the-subscription-itself
23. https://repost.aws/knowledge-center/prevent-unsubscribe-all-sns-topic
24. https://github.com/awsdocs/aws-cdk-guide
25. https://bobbyhadz.com/blog/aws-cdk-add-lambda-permission
26. https://stackoverflow.com/questions/52636929/specifying-a-custom-role-for-lambda-with-the-aws-cdk?rq=3
27. https://stackoverflow.com/questions/61787040/attach-an-existing-role-to-aws-lambda-with-aws-cdk
28. https://medium.com/aws-architech/aws-cdk-attach-permissions-to-existing-role-25399045ba60
29. https://bobbyhadz.com/blog/aws-cdk-iam-role
30. https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_iam.ManagedPolicy.html#static-fromwbrawswbrmanagedwbrpolicywbrnamemanagedpolicyname
31. https://stackoverflow.com/questions/68533000/how-to-attach-a-managed-policy-to-a-an-iam-role-using-the-cdk
32. https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_iam.ManagedPolicy.html
33. https://docs.aws.amazon.com/systems-manager/latest/userguide/reference-cron-and-rate-expressions.html
34. https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html
35. https://github.com/conermurphy/cdk-tutorials/blob/2f9e1665b63d962b766d00aea7ff4f69143a46fe/eventbridge-scheduler/lib/eventbridge-scheduler-stack.ts#L54
36. https://aws.plainenglish.io/creating-an-amazon-eventbridge-scheduler-with-cdk-5fca2086b154