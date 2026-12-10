# Linux User Management and Access Control

## 1. Project Overview

This project demonstrates practical Linux user and group administration, account configuration, and privilege management on Ubuntu Linux.

The objective was to create different categories of Linux accounts, assign appropriate administrative privileges, and verify that access restrictions were functioning correctly.

## 2. Business Scenario

A company needs to provide Linux server access to different categories of users:

- System administrators require administrative privileges.
- Developers require standard user access.
- Testers and auditors require restricted access.
- Application services require dedicated non-interactive system accounts.

The principle of least privilege was applied by ensuring that each account received only the permissions necessary for its responsibilities.

## 3. Environment and Tools

- Operating System: Ubuntu Linux
- Platform: AWS EC2
- Administration: Linux command line
- User management: adduser, useradd, usermod
- Verification: id, getent, sudo

## 4. User Account Creation

The following accounts were created:

| Username | Account type | Privileges |
|---|---|---|
| labadmin | Administrator | sudo |
| developer | Standard user | No sudo |
| tester | Standard user | No sudo |
| auditor | Standard user | No sudo |
| appsvc | System service account | Non-interactive |

### Creating the administrator

```bash
sudo adduser labadmin
sudo usermod -aG sudo labadmin
```

The administrator was added to the sudo group to enable authorized administrative operations.

### Creating standard user accounts

```bash
sudo adduser developer
sudo adduser tester
sudo adduser auditor
```

These accounts were intentionally excluded from the sudo group.

### Creating the application service account

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appsvc
```

The service account was configured without a home directory and with a non-interactive login shell.

## 5. User and Group Verification

The following commands were used to inspect account information:

```bash
id labadmin
id developer
id tester
id auditor
id appsvc
```

To retrieve account information:

```bash
getent passwd | grep -E '^(labadmin|developer|tester|auditor|appsvc):'
```

To inspect the service account:

```bash
getent passwd appsvc
```

The expected login shell for appsvc was:

```text
/usr/sbin/nologin
```

## 6. Administrative Privilege Testing

Administrative access was tested using:

```bash
sudo -u developer sudo whoami
```

The developer account was expected to be denied permission to execute administrative commands.

The administrator was tested using:

```bash
sudo -u labadmin sudo whoami
```

The expected successful output was:

```text
root
```

These tests demonstrate the difference between standard user permissions and administrative privileges.

Additional verification:

```bash
sudo -l -U developer
```

This command displays the sudo permissions assigned to the developer account.

## 7. Linux Commands and Their Purposes

| Command | Purpose |
|---|---|
| adduser | Create a user interactively |
| useradd | Create a user with specified options |
| usermod | Modify an existing user |
| id | Display user and group identity |
| getent passwd | Retrieve account information |
| sudo | Execute authorized privileged commands |
| nologin | Prevent interactive login |

## 8. Security Principles Demonstrated

- Principle of least privilege.
- Separation of administrative and standard accounts.
- Dedicated service accounts.
- Restriction of interactive login for service accounts.
- Verification of effective user privileges.
- Secure handling of temporary passwords.

## 9. Evidence and Screenshots

The evidence  include:

1. User account creation.
2. User group membership verification.
3. Administrator privilege verification.
4. Developer access restriction.
5. Service account configuration.

## 10. Conclusion

This project provided practical experience in Linux account administration and access control.

It demonstrated how to create and manage different categories of accounts, assign administrative privileges, configure service accounts, and verify access restrictions.

