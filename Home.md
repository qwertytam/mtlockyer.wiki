# Set up Selenium on AWS Lambda
## High-Level Architecture

AWS Lambda <-- AWS Event Bridge Scheduleder
   |
   |--> Amazon Cloud Watch
   |
   |<--> AWS Secrets Manager
   |
AWS Lambda Layers <--> Python script
   |
   |
Python library with selenium package
Headless Chromium browser with executable Chrome driver
AWS Managed Secret Manger Layer

## Prerequisites
1. Ubuntu/Linux system
2. Python 3.7+
3. Python library Selenium 3.8.0+
4. Chrome driver 2.3.7+
5. Headless Chromium 1.0.0-41+

## Steps
### 1. Prepare the Python script with Selenium, Chromium, and Chrome Driver dependencies

### 2. Prepare a Python Library with the Selenium Package installed as a zip file

### 3. Prepare headless Chromium & Chrome Driver executables as zip files

### 4. Ensure correct roles and permissions in your AWS Account

### 5. Upload the code prepared in step 1 to AWS Lambda as a function

### 6. Upload the zip files prepared in steps 2 and 3 as layers for the Lambda function

### 7. Add a built-in layer to gain access to the secret manager (used for retrieving credentials)

### 8. Configure the AWS Event Bridge Scheduler to trigger the Lambda function at fixed intervals

### 9. Monitor the application

### 10. Troubleshoot and fine-tune the application


## References
1. https://www.nitorinfotech.com/blog/selenium-webdriver-with-chrome-in-aws-lambda-a-comprehensive-guide/
