S3 storage on the LCP server is managed via the official [AWS SDK](https://github.com/aws/aws-sdk-go/). Version 1 of the AWS SDK reached end of support in 2025, and we plan to upgrade to version 2 in 2026.

This document is a quick "how-to" extracted from the AWS SDK documentation. Setting up S3-compliant accounts is similar, and we let integrators complete this Wiki to add details if necessary.  

- First, [create an AWS account](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/).
- Then, [follow this tutorial](https://aws.amazon.com/getting-started/hands-on/backup-files-to-amazon-s3/) to get used to the AWS console. 

# Create a bucket.
- Connect to the console.
- Search/select "S3".
- Create a bucket with a unique name (see https://docs.aws.amazon.com/AmazonS3/latest/dev/BucketRestrictions.html).
- Select a region.
- Disable "Block all public access".
- Keep "versions" "disabled".
- Keep "encryption" "disabled".
- Create. 

# Make files publicly readable
source: https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteAccessPermissionsReqd.html

- Select the bucket.
- Go to Permissions.
- Add this bucket strategy:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::name-of-your-bucket/*"
        }
    ]
}
```

Obvious: change name-of-your-bucket for the name of your bucket.

# Get your credentials
Source: https://docs.aws.amazon.com/sdk-for-go/v1/developer-guide/setting-up.html

If you don’t have your credentials yet, you can create them by using the AWS Management Console. We recommend that you use IAM access keys instead of AWS root account access keys. IAM lets you securely control access to AWS services and resources in your AWS account.

- Open the IAM console.
- Create a user "lcp-server" + programmatic access 
- Create a group "s3-client" + strategy "AmazonS3FullAccess" 
- Add the user to the group
- No optional key
- Download the csv -> access key + secret access key
- Store it securely.

ex. https://s3.console.aws.amazon.com/s3/buckets/name-of-your-bucket?region=eu-west-3&tab=objects

# Set environment variables
Source: https://docs.aws.amazon.com/sdk-for-go/v1/developer-guide/configuring-sdk.html  

The AWS Region must be provided in the AWS config file (`.aws/config`) or as the AWS_REGION environment variable.

The AWS SDK for Go requires credentials (an access key id and a secret access key) to sign requests to AWS. These are used to sign programmatic requests that you make to AWS. You can specify your credentials either in the AWS credentials file (`.aws/credentials`) or as the AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY environment variables.

ex. on MacOS and Linux
```
$ export AWS_REGION=YOUR_REGION
$ export AWS_ACCESS_KEY_ID=YOUR_AKID
$ export AWS_SECRET_ACCESS_KEY=YOUR_SECRET_KEY
```
Warning: Make sure these environment variables are set permanently.

# Test

Go to https://github.com/aws/aws-sdk-go/ and read the content of `doc.go` carefully. 

Create a Go module called `s3test`.
Copy/paste the sample found in `doc.go` as a new file named `s3test.go` and store it in the `s3test` folder. 
Copy an epub file (e.g. moby-dick.epub) into the same folder.

Try

```
$ go run s3test.go -b name-of-your-bucket -k moby-dick.epub -d 10m < moby-dick.epub
```

-> is now fetchable via something like https://edrlab-lcp-storage.s3.eu-west-3.amazonaws.com/moby-dick.epub
(the exact URL is found in the AWS console, object screen).

# Configure the LCP server 

Read the [LCP Server configuration page](https://github.com/readium/readium-lcp-server/blob/master/README.md) carefully. 

A few S3 parameters are used in the LCP Server codebase, but not described in the LCP Server configuration page, because they don't seem to be used in practice. 

This is the case for the `token` parameter, described in [AWS Temporary Security Credentials in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html), which is potentially used when credentials are defined in the configuration file via a call to [NewStaticCredentials](https://docs.aws.amazon.com/sdk-for-go/api/aws/credentials/#NewStaticCredentials).  

The `endpoint`, `disable_ssl` and `path_style`parameters, described in the [AWS Go SDK](https://docs.aws.amazon.com/sdk-for-go/v1/developer-guide/configuring-sdk.html), [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/) and [S3 path deprecation plan](https://aws.amazon.com/blogs/aws/amazon-s3-path-deprecation-plan-the-rest-of-the-story/), are configurable in lcpencrypt. 

