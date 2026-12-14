# Lab 01: Secure a new AWS account

**Date:** 2026-12-13
**Time spent:** about 1 hour

## Goal
Set up a new AWS account so that it is safe to practise in.

## What I built
- MFA on the root user (authenticator app)
- A monthly cost budget of $10 with email alerts at 85% and 100%
- An IAM user for daily use, in an `admins` group with the AdministratorAccess policy
- MFA on the IAM user

## Steps
1. Created the account with a personal email.
2. Registered an MFA device for the root user and confirmed there are no root access keys.
3. Checked the default monthly cost budget and its alert thresholds.
4. Created an IAM user and an `admins` group, attached AdministratorAccess to the group, and signed in as that user.
5. Added MFA to the IAM user.

## What broke and how I fixed it
- The policy search returned several look-alike AdministratorAccess names. I picked the exact "AdministratorAccess" policy, not the Amplify, Elastic Beanstalk or Audit Manager variants, which only grant admin on one service.

## Security notes
- The root user is no longer used for daily work.
- No access keys exist on the account.
- Every sign-in is protected by MFA.

## What I learned
- The root user and an IAM admin user are different things, and daily work should never use root.
- Why root and IAM users are different
- Creating separate MFAs
- Basic Github commands and interactions using the Terminal
