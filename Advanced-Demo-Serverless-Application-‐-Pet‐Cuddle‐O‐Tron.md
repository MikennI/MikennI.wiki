### Advanced Demo Serverless Application - Pet-Cuddle-O-Tron

This wiki will be chronicling the steps I took to build my first server less app entitled "Pet CuddleOTron". Through the use of Adrian Cantrill's SSA courses, I was able to use Amazon SES, SNS, API Gateway's, Lambda functions and more to achieve this.

The final architecture will look like this:

![image](https://github.com/MikennI/MikennI/assets/136499741/60545950-734b-40fa-a3b6-ec4f8a002671)

***

### Step 1

First I used SES to verify the Pet Cuddle-O-Tron customer and sender email addresses. This will ensure that the lambda email function I create could use SES to automatically send emails.

![image](https://github.com/MikennI/MikennI/assets/136499741/b5dc653c-6202-459d-863e-1a1457d4d670)

### Step 2

Secondly I created a lambda execution role with a cloud formation stack provided with the lesson. After that was done I created my email_reminder lambda function and imported code.

![image](https://github.com/MikennI/MikennI/assets/136499741/1bf95bc3-d139-4b98-85a3-a629cb97efe0)

What this code does is:

* import libraries used for its execution
* connects to SES with the "boto3" client
* sends an email that's passed to it through the state machine 

After replacing the placeholder in the code (FROM_EMAIL_ADDRESS), I deployed the function and noted the ARN for the next section...

### Step 3

In this step I created a Step Function - what this allows the app to do is connect with the lambda function I created earlier to send an email using Amazon SES. 

I first used the provided cloud formation stack to create a state machine role using IAM. These roles would allow the state machine to interact with cloud watch logs as well as access lambda and sns.

Afterwards I went to the Step Functions console and defined a workflow using the following code:

![image](https://github.com/MikennI/MikennI/assets/136499741/1d04fd52-f4c1-4a4e-be19-522217ab2cbf)

What this code does is start at the "wait" state