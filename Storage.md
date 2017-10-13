
# Storage

Codalab gives you the option of using AWS or Azure as your storage of choice. Depending on vendor you use, **you must comment out the one you are not using in the `.env` file.**
The provided AMI is configured for AWS storage. [Advanced: Configure Azure Storage](Dev_Set-up-Azure-data-storage)

## - AWS S3

Sign in or create an AWS account [here](https://aws.amazon.com/s3/) and then create a private and public bucket.


### Creating buckets

1. You don't have to do this if you've already setup Azure Blob Storage!
1. Sign into the AWS Management Console and open the Amazon S3 console [here](https://console.aws.amazon.com/console/)
1. Type `S3` into the Services Search bar, and navigate to the S3 console
1. Create 2 buckets, one named `"whatever-public"` and another `"whatever-private"`
1. Click **Create Bucket**
1. In the **Create a Bucket** dialog box, in the **Bucket Name** box, enter a bucket name. You'll need two buckets, one public and one private. Let's create the public bucket first. Name it `whatever-public`
1. In the **Region** box, choose 'US West (N. California)'. The CODE (important) of this region is: 'us-west-1'. For the codes of other regions see [AWS Regions](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
1. Click **Create**
1. Create another bucket: Click **Create Bucket**
1. In the **Create a Bucket** dialog box, in the **Bucket Name** box, enter a bucket name for your private bucket. Something like `whatever-private`
1. Put these bucket names in your `.env` under `AWS_STORAGE_BUCKET_NAME` and `AWS_STORAGE_PRIVATE_BUCKET_NAME`
1. Make sure the `DEFAULT_FILE_STORAGE` `.env` option is set to `storages.backends.s3boto.S3BotoStorage`

### Setting CORS

Make sure you have your bucket highlighted, click properties button, then click permissions tab. Now edit CORS.

![properties-s3-bucket-perm](https://cloud.githubusercontent.com/assets/13974084/24004263/3808545a-0a3c-11e7-9377-906128e83382.jpg)


In both buckets set CORS as follows:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <CORSRule>
        <AllowedOrigin>*</AllowedOrigin>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedMethod>GET</AllowedMethod>
        <MaxAgeSeconds>3000</MaxAgeSeconds>
        <AllowedHeader>*</AllowedHeader>
    </CORSRule>
</CORSConfiguration>
```

![image](https://cloud.githubusercontent.com/assets/2185159/23929355/b0d1ce94-08e2-11e7-90af-02ee57d0fcf0.png)

![image](https://cloud.githubusercontent.com/assets/2185159/23929367/d406ecaa-08e2-11e7-8ec2-d44a4014ee3b.png)

### Setting Bucket Policies

If you don't already have a user (via Identity and Access Management -- IAM), you'll need to create that [here](https://aws.amazon.com/iam/) and put those key/secret values into your `.env` under `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.

If you're new to IAM you'll need to complete the following steps:
1. Add User
![add user](https://cloud.githubusercontent.com/assets/13974084/24004744/809aaadc-0a3d-11e7-9c2a-df0a0d9c3813.png)

2. Set user to have programmatic access
![programmatic access](https://cloud.githubusercontent.com/assets/13974084/24004748/866b4a3e-0a3d-11e7-8419-abb9841b5e8a.png)

3. Your permissions don't need to be set. Continue to the next step.
![scary permissions box](https://cloud.githubusercontent.com/assets/13974084/24004793/aa1fbc58-0a3d-11e7-80ca-5f8ba9d9f668.png)

4. Copy your special `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` for this user.
![access key and id](https://cloud.githubusercontent.com/assets/13974084/24004836/c6776f5e-0a3d-11e7-88bc-c49f25345907.png)

5. Copy your username, you'll need it for setting up Policies on your `public` and `private` buckets. ![username](https://cloud.githubusercontent.com/assets/13974084/24005099/749f0524-0a3e-11e7-8724-a7776298321b.png)

6. Copy down your AWS account ID by looking at the ***Finding your AWS account ID*** section from [this guide](http://docs.aws.amazon.com/general/latest/gr/acct-identifiers.html), which has been pasted below:

#### Get your AWS account ID

***To view your AWS account ID when signed in as a root account user***

Use your AWS account email address and password to sign in to the AWS Management Console.

If you previously signed in to the console with IAM user credentials, your browser might open your IAM user sign-in page. You can't use the IAM user sign-in page to sign in with your AWS account credentials. Instead, choose Sign-in using root account credentials to go to the AWS account sign-in page.

In the top right of the console, choose your account name or number. Then choose My Security Credentials.

If necessary, in the dialog box, choose Continue to Security Credentials. You can choose the box next to Don’t show me this message again to stop the dialog box from appearing in the future.

Expand the Account Identifiers section to view your AWS account ID.

***To view your AWS account ID when signed in as a federated user***

Sign in to the AWS Management Console as a federated user.

Select Support in the upper right corner of the console and choose Support Center.If necessary, in the dialog box, choose Continue to Security Credentials. You can choose the box next to Don’t show me this message again to stop the dialog box from appearing in the future.

Your AWS account ID appears in the upper right. The account ID for an AWS account is the same for the root account and its IAM users. For more information, see Your AWS Account ID and Its Alias.

### Edit Your Bucket Policy

**Public**


<img width="446" alt="perms" src="https://cloud.githubusercontent.com/assets/13974084/24005414/58168be2-0a3f-11e7-90ef-61b43b98fa2f.png">

The following policy will allow anyone to download this data, like competition logos.

### Replace only the text enclosed in pointed brackets, such as &lt;your-username-here&gt;

```json
{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Sid": "PublicReadForGetBucketObjects",
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::<your-bucket-local>/*"
        },
        {
            "Sid": "",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::<account-number-without-hyphens>:user/<your-username-here>"
            },
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::<your-bucket-local>",
                "arn:aws:s3:::<your-bucket-local>/*"
            ]
        }
    ]
}
```


**Private**

The following policy will disallow people from downloading competitions and submission data, but will retain your access (`root`) and a separate IAM policy (`user/<username-here>`):

```json
{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Sid": "DenyAllButMe",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::<account-number-without-hyphens>:user/<your-username-here>",
                    "arn:aws:iam::<account-number-without-hyphens>:root"
                ]
            },
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::<your-bucket-private>",
                "arn:aws:s3:::<your-bucket-private>/*"
            ]
        },
        {
            "Sid": "DenyAllButMe",
            "Effect": "Deny",
            "NotPrincipal": {
                "AWS": [
                    "arn:aws:iam::<account-number-without-hyphens>:user/<your-username-here>",
                    "arn:aws:iam::<account-number-without-hyphens>:root"
                ]
            },
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::<your-bucket-private>",
                "arn:aws:s3:::<your-bucket-private>/*"
            ]
        }
    ]
}
```

For more details on Bucket Policy syntax and structure, refer to [this guide](http://docs.aws.amazon.com/AmazonS3/latest/dev/s3-bucket-user-policy-specifying-principal-intro.html).

## - Azure blob storage

In order to test uploading and running bundles in CodaLab, you will need to have a [Windows Azure storage account](http://www.windowsazure.com/en-us/pricing/details/storage/ "Windows Azure storage account") and [Azure Service Bus](https://azure.microsoft.com/en-us/services/service-bus/). Once you have set up your Azure account, log on to the [Azure Portal](https://portal.windowsazure.com/) and follow the steps in this section.

## Create storage containers.

1. Log on to the [Azure Portal](https://portal.azure.com).
1. In the left pane, click **Storage**.
1. Select your storage account.
1. At the bottom of the dashboard, click **Manage Access Keys**. Copy your access keys, you'll need them later.
1. At the top of the dashboard page, click **Containers**.
1. At the bottom of the Containers page click **Add**.
1. Create a new container named "bundles". Set the **Access** to "Private".
1. Add another container named "public". Set the **Access** to "Public Blob".

## Add a service bus namespace

1. Install [azure-cli](https://azure.microsoft.com/en-us/documentation/articles/xplat-cli/)
1. From azure-cli `sb namespace create <name> <location>` where `<location>` can be "West US"
1. Log on to the [Azure Portal](https://portal.azure.com).
1. In the left pane, click **Service Bus**.
1. Select the service bus you just created.
1. At the top of the screen click **Queues**.
1. Click **Create a new queue**.
1. Click **Quick Create** and create a new queue named "compute".
1. Click **Create A New Queue**.
1. At the bottom of the screen, click **New**, and create another queue named "response".
1. In the left pane, click **Service Bus**.
1. At the bottom of the page, click **Connection Information**.
1. Copy the following connection information:
    - Namespace name
    - Default issuer
    - Default key
or
    - Shared Access Key Name
    - Shared Access Key Value
    - Default key

## Create a local configuration file

1. Open your local configuration file (`local.py`). If there is no `local.py`, save a copy of `local_sample.py` named `local.py` in the same directory.
1. In the `Azure storage` section, enter your Azure account details:
    ```
    DEFAULT_FILE_STORAGE = 'codalab.azure_storage.AzureStorage'
    AZURE_ACCOUNT_NAME = "<enter name>"
    AZURE_ACCOUNT_KEY = '<enter key>'
    AZURE_CONTAINER = '<public container name>'
    
    BUNDLE_AZURE_CONTAINER = "<private container name>"
    BUNDLE_AZURE_ACCOUNT_NAME = AZURE_ACCOUNT_NAME
    BUNDLE_AZURE_ACCOUNT_KEY = AZURE_ACCOUNT_KEY
    ```

1. In the `Service Bus` section, enter your service bus connection information:
    ```
    SBS_NAMESPACE = '<enter the name of your service bus>'
    SBS_ISSUER = 'owner'
    SBS_ACCOUNT_KEY = '<enter value for 'default key'>'
    SBS_SHARED_ACCESS_KEY_NAME = '<shared access key name>' Note:'RootManageSharedAccessKey' is usually the name 
    SBS_SHARED_ACCESS_KEY_VALUE = '<shared access key value>'
    ```

**Important:** Do not change the values for `DEFAULT_FILE_STORAGE` and `PRIVATE_FILE_STORAGE`, as these parameters contain the name of the Python class which implements the Azure storage back-end for Django.

## Create a local compute configuration file

1. Open `codalab/codalab/codalabtools/compute/sample.config`.
1. Save a copy of `sample.config` named `.codalabconfig` in the same directory.
1. Open `.codalabconfig`.
1. In the `compute-worker` section, enter the configuration settings for the storage account and the compute queue.

    ```
    compute-worker:
        azure-storage:
            account-name: "your account name"
            account-key: "your account key"
        azure-service-bus:
            namespace: "your namespace"
            key: "your secret key"
            shared-access-key-name: "shared access key name" Usually RootManageSharedAccessKey is the name 
            shared-access-key-value: "shared access key value"
            issuer: "owner"
            listen-to: "compute"
        local-root: "D:\\Temp"
    ```

## Enable CORS (Cross-origin resource sharing) on Blob Storage
In order to work with competitions and bundles in your local development environment, you will need to manually enable Cross-origin resource sharing (CORS). CORS is a mechanism that allows many resources on a web page to be requested from another domain outside the domain the resource originated from. Web Browsers commonly apply same origin restriction policy to network requests. CORS relaxes these restrictions allowing domains to give each other permissions for accessing each other's resources.

- Click on your storage account and add the following under `CORS` section:
 - allowed origin = *
 - methods = PUT
 - headers = *
 - max age = 1800 seconds

**Note**: these are policies for a dev env.

