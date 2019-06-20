# Integration Guide

This guide will help you set up your AWS account with an S3 bucket and User to be used by the Standard Notes FileSafe extension.

## AWS

### 1. Log In

Start by logging into your [AWS account](https://console.aws.amazon.com). Make sure to pick your preferred region in the top right corner.

![image](https://user-images.githubusercontent.com/10207818/59792372-ecc72000-92cb-11e9-8070-3f9ea3683059.png)

Check the [list of regions](https://docs.aws.amazon.com/general/latest/gr/rande.html) and take note of the region code you picked. In the example above I picked **Paris** so my region code is **eu-west-3**.

### 2. Create the S3 bucket

In the Services dropdown of the AWS console pick the **S3 storage service** and click on the **Create bucket** button.

Choose a name for your bucket and select the region you chose before.

![image](https://user-images.githubusercontent.com/10207818/59792489-344dac00-92cc-11e9-8c01-f324386e044f.png)

You can **skip directly to step 3** if you don't want any additional features such as _versioning_ or _logging_ for your bucket.

In **step 3** make sure to keep ***Block all public access*** selected.

After confirming your settings you should see your new bucket.

![image](https://user-images.githubusercontent.com/10207818/59792568-59421f00-92cc-11e9-9157-6fab1c6444b1.png)

### Create the IAM user with the required permissions

We'll start by creating the read/write policy for the new bucket, then, we'll create a group with that policy and finally create our user and assign it to our group.

### Create the policy

In the services dropdown select **IAM** and go to **Policies.** Click on the **Create policy** button and you should see the following screen:

![image](https://user-images.githubusercontent.com/10207818/59792596-6e1eb280-92cc-11e9-8c50-b901abb24b54.png)

Now click on the JSON tab and add the following policy configuration:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::<bucket-name>"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:DeleteObject"
            ],
            "Resource": [
                "arn:aws:s3:::<bucket-name>/*"
            ]
        }
    ]
}
```

Make sure to replace **`<bucket-name>`** with the name of the bucket you created in the previous step.

Click on the **Review policy** button, pick the name for your policy and create the policy.

![image](https://user-images.githubusercontent.com/10207818/59792694-b047f400-92cc-11e9-9922-95cc8d9d1435.png)

### Create the group

Back on the **IAM** console pick **Groups** from the side menu and click on **Create New Group.**
Choose your group name, click N**ext Step** and pick the policy you created previously.

![image](https://user-images.githubusercontent.com/10207818/59792752-cce42c00-92cc-11e9-8a24-c0be717b1e14.png)

![image](https://user-images.githubusercontent.com/10207818/59792807-ec7b5480-92cc-11e9-91cd-ce4d2a62f413.png)

After reviewing your configuration create the group.

![image](https://user-images.githubusercontent.com/10207818/59792833-fac97080-92cc-11e9-99c7-c2a86f3dc5b4.png)

### Creating the user

Back on the **IAM** console pick **Users** from the side menu and click on **Add user**.

Choose a user name and make sure to select **Programmatic access.**

![image](https://user-images.githubusercontent.com/10207818/59792864-116fc780-92cd-11e9-8570-66d658524187.png)

On the next screen add our user to the group we just created.

![image](https://user-images.githubusercontent.com/10207818/59792897-29dfe200-92cd-11e9-9228-428ff4b94422.png)

You can skip the tags screen and create the user. 

In the success screen make sure to either download the **CSV** or copy the **Access key ID** and **Secret access key** as you won't be able to view the secret access key in the future.

![image](https://user-images.githubusercontent.com/10207818/59792930-39f7c180-92cd-11e9-943a-525b7da34b68.png)

## Standard Notes

In **Standard Notes** pick **Add New** from the **Integrations** section in **FileSafe**.

![image](https://user-images.githubusercontent.com/10207818/59792973-51cf4580-92cd-11e9-955d-d5d010e9aa3b.png)

In the **Link Integrations** page pick the **AWS S3** option and fill all the required information.

![image](https://user-images.githubusercontent.com/10207818/59793600-d7072a00-92ce-11e9-82a2-5d51842c2c22.png)

![image](https://user-images.githubusercontent.com/10207818/59793006-657aac00-92cd-11e9-9d30-874272d588b8.png)

Copy the code generated to **Standard Notes** and you should see the **AWS S3** integration in the app.

![image](https://user-images.githubusercontent.com/10207818/59793033-74615e80-92cd-11e9-8050-43aa50eb9d37.png)

### Testing the integration

Simply attach a file to your note to test the integration. The file should be available in **Standard Notes** and in your **S3 bucket** under **FileSafe**:

![image](https://user-images.githubusercontent.com/10207818/59793063-89d68880-92cd-11e9-9814-cb0ac188e0ff.png)

![image](https://user-images.githubusercontent.com/10207818/59793081-93f88700-92cd-11e9-962d-b93a1b7e6333.png)

Congratulations **FileSafe** is now integrated with your **S3 bucket**.