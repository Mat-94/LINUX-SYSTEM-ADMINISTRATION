# Project 04: Linux File Permissions and Access Control Lists (ACLs)

## 1. Project Overview

This project demonstrates how to manage file permissions, ownership and access control on an Ubuntu Linux server.

The project uses standard Linux permissions and Access Control Lists (ACLs) to control access to company application files and confidential reports.

The objective was to implement role-based file access, ensuring that employees could only access resources permitted by their responsibilities.

## 2. Business Scenario

A software company has three departments:

| User | Department | Access Requirements |
|---|---|---|
| developer | Development | Read, write and execute |
| tester | Testing | Read-only application access |
| auditor | Audit | Access to authorised reports and specific files |

As the Linux administrator, I was responsible for:

- Creating appropriate directory structures.
- Managing file ownership and group ownership.
- Configuring standard Linux permissions.
- Restricting unauthorised access.
- Using ACLs to grant individual users specific permissions.
- Configuring default ACLs for inherited permissions.
- Testing access using different user accounts.

## 3. Environment and Tools

| Component | Description |
|---|---|
| Operating System | Ubuntu Linux |
| Server | AWS EC2 |
| File Management | Linux commands |
| Permissions | chmod, chown, chgrp |
| ACL Management | setfacl, getfacl |
| User Management | useradd, usermod, adduser |

## 4. Directory Structure

Created the following directory structure:

```text
/srv/company/
    |
    |--- application/
    |       |
    |       |--- app.conf
    |       |--- deployment.txt
    |
    |--- reports/
            |
            |--- audit-report.txt
```

Commands:

```bash
sudo mkdir -p /srv/company/application
sudo mkdir -p /srv/company/reports

sudo touch /srv/company/application/app.conf
sudo touch /srv/company/application/deployment.txt
sudo touch /srv/company/reports/audit-report.txt
```

## 5. Standard Linux Permissions

### Understanding Linux permissions

Linux permissions are divided into three categories:

- Owner
- Group
- Others

Permission values:

| Permission | Numeric Value |
|---|---:|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

### Creating an audit group

```bash
sudo groupadd auditteam
sudo usermod -aG auditteam auditor
```

### Configuring application ownership

```bash
sudo chown -R developer:devteam /srv/company/application
```

### Configuring application permissions

```bash
sudo chmod 750 /srv/company/application
sudo chmod 640 /srv/company/application/*
```

This allows the owner to modify files while members of the development group can read them.

### Configuring audit report permissions

```bash
sudo chown -R root:auditteam /srv/company/reports
sudo chmod 750 /srv/company/reports
sudo chmod 640 /srv/company/reports/audit-report.txt
```

### Configuring the parent directory

```bash
sudo chown root:root /srv/company
sudo chmod 711 /srv/company
```

Execute permission on the parent directory allows authorised users to traverse the path to directories they have permission to access.

## 6. Access Control Lists (ACLs)

Standard Linux permissions sometimes cannot provide the precise access required by an organisation.

ACLs allow administrators to grant permissions to specific users or groups without changing file ownership.

### Installing ACL utilities

```bash
sudo apt update
sudo apt install acl -y
```

### Granting the auditor access to a specific application file

```bash
sudo setfacl -m u:auditor:--x /srv/company/application

sudo setfacl -m u:auditor:r-- /srv/company/application/app.conf
```

The auditor can traverse the application directory and read the specified file without being able to list the directory.

### Inspecting ACL permissions

```bash
getfacl /srv/company/application
getfacl /srv/company/application/app.conf
```

### Removing an ACL entry

```bash
sudo setfacl -x u:auditor /srv/company/application

sudo setfacl -x u:auditor /srv/company/application/app.conf
```

## 7. Default ACLs and Permission Inheritance

Default ACLs allow newly created files and directories to inherit access rules from their parent directory.

For example:

```bash
sudo setfacl -d -m u:auditor:r-x /srv/company/application
```

Inspect the default ACL:

```bash
getfacl /srv/company/application
```

Create a new file:

```bash
sudo -u developer touch /srv/company/application/new-app.conf
```

Inspect the inherited permissions:

```bash
getfacl /srv/company/application/new-app.conf
```

Default ACLs are useful in shared environments because administrators do not need to manually configure every newly created file.

## 8. Testing and Verification

Access was tested using different Linux accounts.

Examples:

**Developer reads application configuration:**

```bash
sudo -u developer cat /srv/company/application/app.conf
```

**Tester reads application configuration:**

```bash
sudo -u tester cat /srv/company/application/app.conf
```

**Auditor attempts to access an unauthorised application file:**

```bash
sudo -u auditor cat /srv/company/application/deployment.txt
```

**Auditor reads the audit report:**

```bash
sudo -u auditor cat /srv/company/reports/audit-report.txt
```

**Inspect configured permissions:**

```bash
ls -lR /srv/company
getfacl /srv/company/application/app.conf
```

Expected results should confirm that authorised users can access their assigned resources and unauthorised users receive permission-denied errors.

## 9. Important Security Considerations

- Apply the principle of least privilege.
- Avoid granting unnecessary write permissions.
- Regularly review user and group memberships.
- Inspect ACL entries and effective permissions.
- Use default ACLs where consistent inherited access is required.
- Test permissions using the actual user accounts rather than relying only on permission listings.

Note: Directory permissions and file permissions must be configured separately. A user generally needs execute permission on directories along the path to access a file. ACL masks can also restrict effective permissions.

## 10. Skills Demonstrated

- Linux file permissions.
- User and group management.
- File and directory ownership.
- chmod, chown and chgrp.
- Access Control Lists.
- Default ACL configuration.
- Permission inheritance.
- Linux security and access control.
- Troubleshooting permission-denied errors.

## 11. Evidence and Screenshots

Screenshots documenting the implementation and verification are stored in the `screenshots/` directory.


1. Company directory structure.
2. File ownership and standard permissions.
3. ACL configuration using getfacl.
4. Successful authorised file access.
5. Permission-denied test.
6. Default ACL inheritance.

## 12. Conclusion

This project provided practical experience in managing Linux file permissions and implementing fine-grained access control.

It demonstrated how Linux administrators can protect company resources by assigning permissions according to employee roles and responsibilities.

These skills are essential for Linux System Administration, DevOps and infrastructure security.
