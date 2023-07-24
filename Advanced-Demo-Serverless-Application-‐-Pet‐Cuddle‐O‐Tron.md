### Advanced Demo Serverless Application - Pet-Cuddle-O-Tron

This wiki will be chronicling the steps I took to build my first server less app entitled "Pet Cuddle-O-Tron". Through the use of Adrian Cantrill's SSA courses, I was able to use Amazon SES, SNS, API Gateway's, Lambda functions and more to achieve this.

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
* sends an email that's passed to it through the step function

After replacing the placeholder in the code (FROM_EMAIL_ADDRESS), I deployed the function and noted the ARN for the next section...

### Step 3

In this step I created a Step Function - what this allows the app to do is connect with the lambda function I created earlier to send an email using Amazon SES. 

I first used the provided cloud formation stack to create a step function role using IAM. These roles would allow the step function to interact with cloud watch logs as well as access lambda and sns.

Afterwards I went to the Step Functions console and defined a workflow using the following code:

![image](https://github.com/MikennI/MikennI/assets/136499741/1d04fd52-f4c1-4a4e-be19-522217ab2cbf)

This code starts at the "wait" state - when the number of seconds expires, then it goes on to the next state. In the email state, the task is completed then it moves to the next state. Essentially it invokes the lambda function with a specific ARN. Afterwards it provides a payload which is the input for the step function. The final state, "Next State" is just a completion of the step function.

After replacing "EMAIL_LAMBDA_ARN" with the ARN from the last step, afterwards I assigned the corresponding IAM permission role, changed the log level to ALL, and created my step function. 

Finally I copied the arn for the step function for the next step...

### Step 4

In this step I created the front end API for this serverless application. The front end loads from an S3 bucket, uses API Gateway for the API endpoint, and uses Lambda for the back end operations. The most important thing is copying the invoke url supplied by the API Gateway. For the sake of simplicity I will not chronicle the steps here as this took a long time!

### Step 5

In this stage I created and S3 bucket that will load the front end of the Pet Cuddle-O-Tron. 

Firstly I created an S3 bucket with the "block public access" option unticked. Afterwards I edited the properties of this bucket to allow static website hosting and supplied the corresponding index and error.html documents.

I also went in and edited the permissions of the bucket with the following code:

![image](https://github.com/MikennI/MikennI/assets/136499741/c09740c9-f1d7-4565-99ae-612eef23c40a)

After replacing the placeholder with the S3 arn I saved the changes.

I downloaded a supplemental zip that has the frontend files for the application. I edited the serverless.js file and replaced a line of code with the invoke URL supplied by the API gateway. This would ensure that the S3 bucket could communicate the with API Gateway.

![image](https://github.com/MikennI/MikennI/assets/136499741/a4b01ac8-fcb1-4d2e-8f09-07c31d69432a)
(invoke url highlighted)

After uploading the files, I could now access the serverless application!

Now to open the application...

![image](https://github.com/MikennI/MikennI/assets/136499741/1d2f35ef-bb6e-4a01-909d-22bcebb804d6)

After all the fields are filled out, the "Email Minion" button executes the java script inside my browser which will send API gateway a command that indicates which button is clicked and what is filled in each box.

After filling out some test commands, I consulted my step machine and it looks like everything worked :)

![image](https://github.com/MikennI/MikennI/assets/136499741/59f5f512-fc34-4960-a744-1c1bd45f23a9)






