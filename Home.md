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
```python
"""lambda_function.py"""

import json
import logging

from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options as ChromeOptions

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def initialise_driver() -> webdriver.Chrome:
    """
    Initialize selenium Chrome webdriver
    """

    logger("initialise_driver()")
    chrome_options = ChromeOptions()
    chrome_options.binary_location = "/opt/headless-chromium"
    chrome_options.add_argument("--headless")
    chrome_options.add_argument("--no-sandbox")
    chrome_options.add_argument("--single-process")
    chrome_options.add_argument("--disable-dev-shm-usage")

    service = Service(
        executable_path="/opt/chromedriver", log_output="/tmp/chromedriver.log"
    )

    logger("set options and service; initi driver")
    driver = webdriver.Chrome(options=chrome_options, service=service)

    logger("returning driver")
    return driver


def lambda_handler(event, context) -> dict:
    """
    For AWS Lambda event
    """
    driver = initialise_driver()

    url = event.get("url")
    driver.get(url)

    logger.info("Page title: %s", driver.title)

    body = {
        "title": driver.title,
    }

    response = {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json",
        },
        "body": json.dumps(body),
    }
    driver.close()
    driver.quit()

    return response
```

### 2. Prepare a Python Library with the Selenium Package installed as a zip file
```console
> mkdir selenium_chromium
> cd selenium_chromium

> python3 -m venv .venv
> python3 -m pip install -t .venv/lib/python3.12/site-packages selenium

> mkdir -p selenium/python/lib
> cp -r .venv/lib/ selenium/python/lib

> cd selenium
> zip -r python.zip python
> cd ..

```

### 3. Prepare headless Chromium & Chrome Driver executables as zip files
```console
> mkdir -p chromedriver
> cd chromedriver

# Get json of latest stable version, then get url from json using jq command
# may need to install jq e.g. brew install jq
> url=$(curl -X GET GET https://googlechromelabs.github.io/chrome-for-testing/last-known-good-versions-with-downloads.json | jq -r '.channels.Stable.downloads.chromedriver[] | select(.platform == "linux64") | .url')
> curl -SL "$url" > chromedriver.zip
> unzip chromedriver.zip
> rm chromedriver.zip

> curl -SL https://github.com/adieuadieu/serverless-chrome/releases/download/v1.0.0-57/stable-headless-chromium-amazonlinux-2.zip > headless-chromium.zip
> unzip headless-chromium.zip
> rm headless-chromium.zip

> zip -r chromedriver.zip chromedriver-linux64 headless-chromium
> cd ..
```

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
