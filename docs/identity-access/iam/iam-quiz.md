# IAM – Chapter Quiz

**Instructions**
- 15 multiple-choice questions.
- Choose the single best answer for each question.
- Try answering all questions before checking the answer key.
- Each question is worth 1 mark.

---

## Section 1: IAM Fundamentals

### Question 1

Which statement about AWS IAM is correct?

A. IAM is a regional service, and users must be created separately in each Region.

B. IAM is a global service used to manage access to AWS resources.

C. IAM is only used to manage access to EC2 instances.

D. IAM automatically grants all users administrator permissions.

### Question 2

A company has 50 employees who require different levels of access to AWS resources. What is the recommended way to organise their permissions using IAM groups?

A. Create one IAM user and share its credentials with all employees.

B. Create individual IAM users and assign them to appropriate groups.

C. Create a separate AWS account for every employee.

D. Attach all permissions directly to the root account.

### Question 3

Which statement about IAM groups is TRUE?

A. Groups can contain other groups.

B. Every IAM user must belong to exactly one group.

C. An IAM user can belong to multiple groups.

D. Groups can only contain IAM roles.

---

## Section 2: IAM Policies and Permissions

### Question 4

What is the primary purpose of an IAM policy?

A. To create AWS resources automatically.

B. To define permissions specifying which actions are allowed or denied.

C. To monitor AWS service performance.

D. To encrypt all data stored in AWS.

### Question 5

Which element in an IAM policy specifies whether an action is allowed or denied?

A. Action

B. Resource

C. Effect

D. Condition

### Question 6

Which of the following is the correct policy language version commonly used in IAM policies?

A. `2008-10-17`

B. `2012-10-17`

C. `2020-01-01`

D. `2024-10-17`

### Question 7

An IAM user receives permissions through an IAM group. What type of policy can be attached to the group so its users inherit the permissions?

A. Group policy

B. Resource policy

C. Network policy

D. Security group policy

---

## Section 3: MFA and IAM Roles

### Question 8

A company wants to improve the security of its AWS root account. Which action provides an additional layer of authentication?

A. Create another root account.

B. Enable Multi-Factor Authentication (MFA).

C. Disable password authentication.

D. Share the root credentials with the IT team.

### Question 9

An EC2 instance needs permission to retrieve files from an Amazon S3 bucket. What is the recommended way to grant this access?

A. Store the root account access keys inside the EC2 instance.

B. Create an IAM user and hardcode its access keys into the application.

C. Attach an IAM role with the required S3 permissions to the EC2 instance.

D. Make the S3 bucket publicly accessible.

### Question 10

Which of the following is a common use case for IAM roles?

A. Giving an EC2 instance permission to access AWS services.

B. Increasing the CPU capacity of an EC2 instance.

C. Automatically backing up an S3 bucket.

D. Creating a new AWS Region.

---

## Section 4: IAM Security Tools

### Question 11

An administrator wants to generate a report showing the credential status of IAM users across an AWS account.

Which tool should be used?

A. IAM Access Advisor

B. IAM Credentials Report

C. AWS CloudTrail

D. AWS Config

### Question 12

An administrator wants to review which AWS services an IAM user has permissions to access and when those services were last accessed.

Which tool should be used?

A. IAM Credentials Report

B. AWS Trusted Advisor

C. IAM Access Advisor

D. Amazon CloudWatch

---

## Section 5: Security Best Practices

### Question 13

A developer only needs permission to read objects from a specific S3 bucket. Which IAM principle should guide the administrator when granting permissions?

A. Full administrative access.

B. Principle of least privilege.

C. Shared access.

D. Root account delegation.

### Question 14

Which of the following is an IAM security best practice?

A. Share access keys among developers to simplify access management.

B. Use the root account for everyday administration.

C. Give every employee administrator permissions.

D. Use individual identities and grant only the permissions required.

### Question 15

An application running on an EC2 instance requires programmatic access to AWS services. Which approach is generally preferred?

A. Hardcode long-term access keys in the application source code.

B. Upload access keys to a public GitHub repository.

C. Attach an IAM role to the EC2 instance.

D. Use the root account credentials.

---

# Answer Sheet

| Question | Your answer |
|---|---|
| 1 | |
| 2 | |
| 3 | |
| 4 | |
| 5 | |
| 6 | |
| 7 | |
| 8 | |
| 9 | |
| 10 | |
| 11 | |
| 12 | |
| 13 | |
| 14 | |
| 15 | |

---

# Answer Key and Explanations

<details>
<summary>Click to reveal the answers</summary>

### Question 1 — B

IAM is a global AWS service used to manage identities and permissions across an AWS account.

### Question 2 — B

Create individual IAM users for employees and organise them into groups based on their responsibilities. This makes permission management easier.

### Question 3 — C

An IAM user can belong to multiple groups, or no group at all. Groups can contain users but cannot contain other groups.

### Question 4 — B

IAM policies are JSON documents that define which actions are allowed or denied on specified AWS resources.

### Question 5 — C

The `Effect` element specifies whether a statement allows or denies access.

### Question 6 — B

The commonly used IAM policy language version is `2012-10-17`.

### Question 7 — A

A policy attached to an IAM group grants permissions to users who belong to that group.

### Question 8 — B

MFA adds an additional authentication factor beyond the password, improving account security.

### Question 9 — C

An IAM role provides temporary credentials and permissions to the EC2 instance. This avoids storing long-term access keys in the instance.

### Question 10 — A

IAM roles are commonly used to grant AWS services, such as EC2 and Lambda, permission to access other AWS resources.

### Question 11 — B

The IAM Credentials Report provides an account-level report showing IAM users and their credential status.

### Question 12 — C

IAM Access Advisor shows the services an identity has permissions to access and when those services were last accessed.

### Question 13 — B

The principle of least privilege means granting only the permissions necessary to perform a task.

### Question 14 — D

Individual identities improve accountability, while least-privilege permissions reduce unnecessary access.

### Question 15 — C

An IAM role attached to an EC2 instance is generally preferred because it provides temporary credentials without requiring long-term access keys in the application.

</details>

---

## Score Guide

| Score | Assessment |
|---|---|
| 13–15 | Excellent – Strong understanding |
| 10–12 | Good – Review the questions you missed |
| 7–9 | Fair – Revisit the relevant IAM topics |
| 0–6 | Needs improvement – Review the IAM chapter again |

**End of IAM Chapter Quiz**