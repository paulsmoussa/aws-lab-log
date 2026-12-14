# Lab 02: EC2, a private S3 bucket and CloudTrail

**Date:** 2026-12-13
**Time spent:** about 2 hours

## Goal
Launch and connect to an EC2 instance securely, confirm that a new S3 bucket is private by default, and find my own actions in CloudTrail.

## What I built
- A `t3.micro` Amazon Linux 2023 instance with key-pair authentication and SSH allowed only from my own IP
- An encrypted root volume
- A private S3 bucket with Block Public Access on and default encryption
- A review of the matching CloudTrail events

## Steps
1. Created a key pair and a security group with SSH from My IP only, then launched the instance.
2. Connected from my Mac with `ssh -i` and ran `whoami`, `uname -a` and `df -h /`.
3. Tested IMDSv2: a plain metadata request returned HTTP 401, and a request with a session token returned the instance ID.
4. Terminated the instance, deleted the key pair and the security group, and deleted the key file from my Mac.
5. Created a private bucket, uploaded a text file, and confirmed that the object URL returns AccessDenied.
6. Emptied and deleted the bucket.
7. Looked up `RunInstances`, `TerminateInstances`, `CreateKeyPair`, `CreateBucket`, `PutBucketEncryption` and `DeleteBucket` in CloudTrail Event history.

## What broke and how I fixed it
- I planned to use browser-based EC2 Instance Connect with SSH limited to My IP. That combination does not work, because the connection comes from AWS's own addresses, not mine. I switched to a key pair and SSH from my own terminal.

## What CloudTrail showed
- Each management action recorded who did it (`userIdentity`), when, from where, and the request and response details.
- Some events have no user name. They are actions AWS services took on my behalf, such as KMS grants and network interface cleanup.
- `PutBucketEncryption` appeared in the same second as `CreateBucket`, because S3 now applies default encryption to new buckets.
- Reading and writing S3 objects (the upload and the AccessDenied attempt) did not appear. Those are data events, and they need a trail with data events turned on.
- Event history keeps only 90 days of management events.

## Security notes
- SSH was never open to the internet, only to my own IP.
- IMDSv2 was required, so a simple one-request metadata attack would fail.
- The S3 bucket stayed private, and every resource was deleted at the end.

## What I learned
- Navigate through AWS environment
