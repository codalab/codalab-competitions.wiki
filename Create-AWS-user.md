# Create AWS user

If you're new to IAM you'll need to complete the following steps:

0. Open a text editor (Notepad etc.) and save the file on your computer as config.txt, so you can easily copy and paste and save all important keys.

1. Click 'Users' in the IAM menu, then 'Add User':
![add user](https://cloud.githubusercontent.com/assets/13974084/24004744/809aaadc-0a3d-11e7-9c2a-df0a0d9c3813.png)

Choose a name for your user. In this tutorial, we call the user 'orange'.

2. Set user to have programmatic access by checking this box:
![programmatic access](https://cloud.githubusercontent.com/assets/13974084/24004748/866b4a3e-0a3d-11e7-8419-abb9841b5e8a.png)

3. Your permissions don't need to be set. Continue to the next steps until you reach 'Review':
![scary permissions box](https://cloud.githubusercontent.com/assets/13974084/24004793/aa1fbc58-0a3d-11e7-80ca-5f8ba9d9f668.png)
Click 'Create user'.

4. Copy your special `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` for this user.
![access key and id](https://cloud.githubusercontent.com/assets/13974084/24004836/c6776f5e-0a3d-11e7-88bc-c49f25345907.png)

5. Finish user creation and go to the list of your users. Click user 'orange'. Copy your username ARN, you'll need it for setting up Policies on your `public` and `private` buckets. 


![username](https://cloud.githubusercontent.com/assets/13974084/24005099/749f0524-0a3e-11e7-8724-a7776298321b.png)

6. Copy down your AWS account ID (12 digits) from the ARN number:

E.g. for ARN = 
`arn:aws:iam::555555555555:user/orange`
the ID is: `555555555555`.


<!--- 
# Get your AWS account ID (12 digits, e.g. 5555-5555-5555)

**To view your AWS account ID when signed in as a root account user (default)**

Use your AWS account email address and password to sign in to the AWS Management Console.

If you previously signed in to the console with IAM user credentials, your browser might open your IAM user sign-in page. You can't use the IAM user sign-in page to sign in with your AWS account credentials. Instead, choose Sign-in using root account credentials to go to the AWS account sign-in page.

In the top right of the console, choose your account name or number. Then choose My Security Credentials.

If necessary, in the dialog box, choose Continue to Security Credentials. You can choose the box next to Don’t show me this message again to stop the dialog box from appearing in the future.

Expand the Account Identifiers section to view your AWS account ID.

**To view your AWS account ID when signed in as a federated user**

Sign in to the AWS Management Console as a federated user.

Select Support in the upper right corner of the console and choose Support Center.If necessary, in the dialog box, choose Continue to Security Credentials. You can choose the box next to Don’t show me this message again to stop the dialog box from appearing in the future.

Your AWS account ID appears in the upper right. The account ID for an AWS account is the same for the root account and its IAM users. For more information, see Your AWS Account ID and Its Alias.

-->