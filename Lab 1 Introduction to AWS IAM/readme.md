# Lab 1: Introduction to AWS IAM

This lab demonstrates how AWS Identity and Access Management (IAM) controls access to AWS services using users, groups, and permission policies. It follows a role-based scenario to verify the principle of least privilege across Amazon S3 and Amazon EC2.
<br>
## Business Scenario

A growing organization uses Amazon EC2 instances and Amazon S3 storage and needs to grant new staff only the permissions required for their job function.
<br><br>

<img width="900" height="500" alt="lab-scenario" src="https://github.com/user-attachments/assets/16e9f3f9-f8db-431a-9449-93abb6805fd1" /><br><br>

| IAM User | IAM Group | Attached Policy | Policy Type | Permissions |
| --- | --- | --- | --- | --- |
| `user-1` | `S3-Support` | `AmazonS3ReadOnlyAccess` | AWS Managed | Read-only access to Amazon S3 buckets and objects |
| `user-2` | `EC2-Support` | `AmazonEC2ReadOnlyAccess` | AWS Managed | Read-only access to view EC2, ELB, CloudWatch, and Auto Scaling |
| `user-3` | `EC2-Admin` | Inline policy | Inline | View (`Describe`), start, and stop Amazon EC2 instances |

<br>

## Lab Objectives

- Explore pre-created IAM users, user groups, and their attached policies.
- Assign IAM users to groups based on their job roles.
- Locate the account-specific IAM user sign-in URL.
- Test and verify effective permissions for `user-1`, `user-2`, and `user-3` across Amazon S3 and Amazon EC2.

## Lab Tasks & Walkthrough

### Task 1: Explore IAM Users and Groups

1. Open the IAM console and navigate to **Users** to review the pre-created identities (`user-1`, `user-2`, and `user-3`). None of them have direct permissions or group memberships initially.

   <img width="1196" height="429" alt="Screenshot 2026-12-29 160154" src="https://github.com/user-attachments/assets/d747f6d2-c99e-4cd6-8d11-13e41bd211a7" />

2. Navigate to **User groups** to inspect the pre-created groups (`EC2-Admin`, `EC2-Support`, and `S3-Support`) and their defined policies.

   <img width="1105" height="361" alt="Screenshot 2026-12-29 155948" src="https://github.com/user-attachments/assets/548b5b20-6bc5-468d-849f-ff63b0687f34" />

3. Expand each group's policy under the **Permissions** tab to compare AWS Managed policies (`AmazonEC2ReadOnlyAccess`, `AmazonS3ReadOnlyAccess`) with the custom inline policy on `EC2-Admin`.

### Task 2: Add Users to Groups

Assign each user to the group that matches their role so they inherit permissions through group membership rather than direct user policies.

1. **Task 2a** (`S3-Support`): Open the `S3-Support` group and go to the **Users** tab (initially empty with `0` users).
2. Choose **Add users**, select `user-1`, and confirm.

   <img width="1282" height="498" alt="Screenshot 2026-12-29 160143" src="https://github.com/user-attachments/assets/c387db4d-5607-4a34-8cb3-47ed8e7542b2" />

3. **Task 2b** (`EC2-Support`): Repeat the process to add `user-2` to the `EC2-Support` group.
4. **Task 2c** (`EC2-Admin`): Repeat the process to add `user-3` to the `EC2-Admin` group.
5. Return to **User groups** and confirm that each group shows `1` user.

   <img width="899" height="385" alt="image" src="https://github.com/user-attachments/assets/1daafd96-d883-4920-bdf1-cccafaa947fb" />

### Task 3: Locate IAM Sign-In URL and Test Permissions

1. Open the IAM **Dashboard** and copy the **Sign-in URL for IAM users in this account** so each user can be tested in an isolated browser session.

   <img width="1274" height="452" alt="Screenshot 2026-12-29 160359" src="https://github.com/user-attachments/assets/eb85bbab-70f2-45f4-aa42-8c9f36d44ffa" />

#### Task 3a: Verify `user-1` (`S3-Support`) Access

1. Open the Amazon S3 console and browse the existing bucket. Read-only access succeeds, confirming `AmazonS3ReadOnlyAccess` is inherited from `S3-Support`.

   <img width="1323" height="498" alt="Screenshot 2026-12-29 160618" src="https://github.com/user-attachments/assets/8296f32e-21c8-4f91-9391-a8c4fefd6af9" />

2. Open the Amazon EC2 console and navigate to **Instances**. The console displays an authorization error for `ec2:DescribeInstances`, confirming `user-1` has no EC2 permissions.

   <img width="1332" height="520" alt="Screenshot 2026-12-29 160740" src="https://github.com/user-attachments/assets/99a39a00-dc27-4a48-a283-e98853968c4f" />

#### Task 3b & 3c: Verify `user-2` (`EC2-Support`) Access

1. Open the Amazon EC2 console and navigate to **Instances**. `user-2` can view the running EC2 instances.
2. Select the running EC2 instance, open **Instance state**, and choose **Stop instance**. Confirm the action in the **Stop instance** dialog.

   <img width="1126" height="291" alt="Screenshot 2026-12-29 161051" src="https://github.com/user-attachments/assets/1da85eb2-e917-4a69-a72c-c16ee53c066d" />

3. The request fails with an authorization error for `ec2:StopInstances`, proving `EC2-Support` grants view-only permissions.

   <img width="1302" height="544" alt="Screenshot 2026-12-29 161119" src="https://github.com/user-attachments/assets/a06984c4-2597-4f76-99cc-696149a40008" />

4. Open the Amazon S3 console. The console reports insufficient permissions for `s3:ListAllMyBuckets`, confirming `user-2` has no S3 access.

   <img width="1315" height="383" alt="Screenshot 2026-12-29 161139" src="https://github.com/user-attachments/assets/cb817dea-242b-4dcd-b1a4-a038aa437d5f" />

#### Task 3d & 3e: Verify `user-3` (`EC2-Admin`) Access

1. Open the Amazon EC2 console and navigate to **Instances**.
2. Select the running EC2 instance, open **Instance state**, choose **Stop instance**, and confirm.

   <img width="879" height="306" alt="Screenshot 2026-12-29 161451" src="https://github.com/user-attachments/assets/b8de6d3e-216e-451a-8f93-e4cc1bb0b67d" />

3. The console confirms that stopping the instance was successfully initiated and it enters the **Stopping** state, verifying the inline policy on `EC2-Admin` permits stopping EC2 instances.

## Conclusion

This lab demonstrated how IAM groups simplify permission management by attaching policies once to a group and assigning users based on job function. Testing each identity confirmed that AWS enforces least-privilege access strictly: `user-1` could view S3 buckets but not EC2 instances, `user-2` could inspect EC2 instances without stopping them or listing S3 buckets, and `user-3` had the elevated permissions required to stop the EC2 instance. It also highlighted the difference between reusable AWS Managed policies and single-purpose inline policies.
