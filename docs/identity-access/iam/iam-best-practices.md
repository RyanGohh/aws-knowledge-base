# IAM – Security Best Practices

## 1. Don't Use the Root Account for Everyday Tasks

When you create an AWS account, AWS automatically creates a root user.

The root user has unrestricted access to the AWS account and its resources.

**Best practices:**
- Use the root user only for tasks that specifically require root-user credentials.
- Do not use it for everyday administration or development.
- Enable MFA to protect the root user.
- Never share root-user credentials.
- Avoid creating root-user access keys.

**Example:**

If you need to create EC2 instances, manage S3 buckets or configure security groups, use an appropriately permissioned IAM identity instead of the root user.

## 2. One Physical User = One AWS Identity

Each person should have their own identity rather than sharing login credentials.

**Why?**
- Track individual activities.
- Identify who performed specific actions.
- Revoke access for one person without affecting everyone else.
- Assign permissions according to job responsibilities.

**Example:**

If Alice, Bob and Charlie share the same AWS login, it becomes difficult to determine who performed a particular action.

Instead, each person should have their own identity.

**Modern AWS recommendation:** For workforce access, AWS recommends IAM Identity Center or federation with an identity provider in many environments. IAM users are still supported, but are not the preferred default for human users.

## 3. Assign Users to Groups and Assign Permissions to Groups

Instead of assigning permissions individually to every user, group users according to their job functions.

**Example:**

- Developers receive permissions to work with development resources.
- Administrators receive permissions to manage the AWS environment.

**Benefits:**
- Easier permission management.
- Less repetitive work.
- Consistent permissions for people performing similar roles.
- Easier onboarding and offboarding.

**Remember:**
- IAM groups contain users, not other groups.
- A user can belong to multiple groups.
- Permissions assigned to a group are inherited by its members.

## 4. Create a Strong Password Policy

A password policy defines the password requirements for IAM users.

AWS allows you to configure requirements such as:

- Minimum password length.
- Required character types.
- Uppercase and lowercase letters.
- Numbers.
- Non-alphanumeric characters.
- Allowing IAM users to change their own passwords.
- Preventing password reuse.
- Password expiration.

**Important:** Although AWS supports password expiration settings, forcing regular password changes is not automatically a security improvement. Current security guidance generally favours strong, unique passwords, MFA and changing passwords when compromise is suspected, rather than arbitrary periodic changes.

## 5. Use and Enforce MFA

Multi-Factor Authentication (MFA) adds an additional layer of protection beyond passwords.

**Best practices:**
- Enable MFA for the root user.
- Require MFA for IAM users where applicable.
- Prefer phishing-resistant options such as FIDO security keys and passkeys.

**Remember:** A compromised password alone should not be enough to authenticate when MFA is properly enforced.

## 6. Create and Use IAM Roles for AWS Services

AWS services sometimes need permission to access other AWS services on your behalf.

Instead of storing permanent credentials inside an application or server, assign an IAM role to the workload.

**Example: EC2 accessing an S3 bucket**

Imagine you have an EC2 instance running an application. The application needs to retrieve files from an S3 bucket.

**How it works:**

1. Create an IAM role with the required S3 permissions.
2. Attach the role to the EC2 instance through an instance profile.
3. The application obtains temporary credentials from the EC2 instance metadata service.
4. The application uses those credentials to access S3.

**Advantages:**
- No need to hardcode access keys in application code.
- No need to manually distribute long-term credentials.
- Temporary credentials are automatically refreshed.
- Permissions can be controlled through IAM policies.

Common AWS workloads that use IAM roles:
- EC2 instances.
- Lambda functions.
- CloudFormation.

**Key takeaway:** Use IAM roles and temporary credentials for AWS workloads wherever possible.

## 7. Use Access Keys for Programmatic Access (CLI / SDK)

Programmatic access means interacting with AWS through code or commands rather than manually using the AWS Management Console.

Two common examples:

- **AWS CLI:** Running AWS commands from a terminal.
- **AWS SDK:** Writing application code that interacts with AWS services.

Access keys typically consist of:

| Component | Purpose |
|---|---|
| Access Key ID | Identifies the access key |
| Secret Access Key | Used to authenticate requests |

Example AWS CLI command:

```bash
aws s3 ls
```

The CLI needs valid AWS credentials to authenticate the request.

**Important security considerations:**

- Never share access keys.
- Never upload access keys to GitHub.
- Never hardcode credentials into application source code.
- Never store credentials in plaintext.
- Rotate long-term access keys when they are required.
- Prefer temporary credentials through IAM roles or federation whenever possible.

**Modern AWS recommendation:** Access keys are not the preferred default for programmatic access. AWS recommends temporary credentials wherever possible. Long-term IAM user access keys should be reserved for cases that genuinely require them.

## 8. Audit Permissions Using IAM Security Tools

AWS provides tools to help administrators review account credentials and permissions.

| Tool | Purpose |
|---|---|
| IAM Credentials Report | Account-level report showing users and the status of their credentials. |
| IAM Access Advisor | Shows services an identity has permissions for and when those services were last accessed. |
| IAM Access Analyzer | Helps identify unintended external access, validate policies and generate policies based on access activity. |

These tools help administrators:
- Identify unused credentials.
- Identify users who no longer need access.
- Review permissions.
- Find potentially excessive or unused permissions.

## 9. Never Share IAM Users and Access Keys

Each user should have their own identity and credentials.

Never share:
- IAM usernames and passwords.
- Access Key IDs.
- Secret Access Keys.
- MFA credentials.

If multiple employees share the same IAM credentials, it becomes difficult to identify who performed a particular action.

If an employee leaves the organisation, their access can be revoked without affecting other users.

---

## 10. Summary – IAM Security Best Practices

| Best Practice | Explanation |
|---|---|
| Protect the root user | Use only for tasks requiring root access; enable MFA. |
| Individual identities | One person should have their own identity. |
| Use IAM groups | Manage permissions by job function. |
| Strong password policy | Require strong, unique passwords. |
| Enforce MFA | Add another layer of authentication. |
| Use IAM roles | Give AWS services temporary credentials. |
| Protect access keys | Avoid long-term keys where possible; never share them. |
| Audit permissions | Use IAM Credentials Report, Access Advisor and Access Analyzer. |
| Never share credentials | Maintain accountability and security. |

## 11. SAA-C03 Exam Tips

- Root user should not be used for everyday tasks.
- Always protect the root user with MFA.
- Use individual identities rather than shared accounts.
- Use groups to simplify permission management.
- Apply the principle of least privilege.
- Use IAM roles for EC2, Lambda and other AWS workloads.
- Prefer temporary credentials over long-term access keys.
- Never store access keys in application code or public repositories.
- Use IAM Credentials Report and Access Advisor to review credentials and permissions.

## 12. 30-Second Revision

IAM security best practices are about ensuring that the right identity has the right permissions at the right time.

Protect the root user, use individual identities, assign permissions through groups, enforce MFA, apply least privilege, use IAM roles for AWS services, protect access keys and regularly audit permissions.