
# Lab 03 - Linux Users and Groups

## Date Completed

December 13, 2026

## Objective

Develop hands-on Linux system administration skills by creating user accounts, managing passwords, configuring groups, verifying administrative privileges, and removing user accounts in Red Hat Enterprise Linux (RHEL).

## Lab Environment

- Host Operating System: Windows 11
- Virtualization Platform: Oracle VirtualBox
- Guest Operating System: Red Hat Enterprise Linux (RHEL)
- Administrator Account: linuxadmin
- Test User Account: testuser
- Custom Group: itadmins

## Tasks Completed

- Identified the current user.
- Verified user and group identification numbers.
- Verified administrative privileges using sudo.
- Created a new Linux user account.
- Configured a user password.
- Created a custom Linux group.
- Added a user to a supplementary group.
- Verified group membership.
- Deleted a user account and requested removal of its home directory.
- Verified successful account removal.
- Troubleshot password authentication errors.

## Linux Commands Practiced

| Command | Purpose |
|---|---|
| whoami | Display the current effective username |
| id | Display user and group information |
| sudo | Execute commands with elevated privileges |
| useradd | Create a user account |
| passwd | Set or change a user password |
| groupadd | Create a group |
| usermod | Modify a user account |
| userdel | Delete a user account |

## Hands-On Exercises

### Identify Current User

```bash
whoami
```

Output:

```text
linuxadmin
```

### Verify User and Group Information

```bash
id
```

Verified that linuxadmin has a UID of 1000 and belongs to the wheel group.

### Verify Administrative Privileges

```bash
sudo whoami
```

Output:

```text
root
```

Successfully verified elevated administrative privileges.

### Create a New User Account

```bash
sudo useradd -m testuser
id testuser
```

The -m option creates the user's home directory.

Verified that testuser was assigned UID 1001 and GID 1001.

### Configure User Password

```bash
sudo passwd testuser
```

Output:

```text
passwd: password updated successfully
```

### Create a Linux Group

```bash
sudo groupadd itadmins
```

Created a custom group named itadmins.

### Add User to Group

```bash
sudo usermod -aG itadmins testuser
```

The -aG options append a supplementary group without removing existing group memberships.

### Verify Group Membership

```bash
id testuser
```

Output:

```text
uid=1001(testuser) gid=1001(testuser) groups=1001(testuser),1002(itadmins)
```

Successfully verified that testuser was added to the itadmins group.

### Delete User Account

```bash
sudo userdel -r testuser
```

The -r option removes the user's home directory and mail spool along with the account.

### Verify User Removal

```bash
id testuser
```

Output:

```text
id: 'testuser': no such user
```

Successfully verified that the user account was removed.

## Troubleshooting

### Issue 1 - Sudo Authentication Failure

Initially entered an incorrect password when attempting to execute a command with sudo.

Resolution:

Entered the correct password and successfully verified root privileges.

### Issue 2 - Password Complexity Warning

Received a password warning indicating that the password failed the dictionary check.

Resolution:

Selected a stronger password.

### Issue 3 - Password Confirmation Mismatch

Received the following errors:

```text
Sorry, passwords do not match.
passwd: Authentication token manipulation error
passwd: password unchanged
```

Resolution:

Executed the passwd command again and entered matching passwords.

Successfully updated the user password.

## Security Best Practices

- Use strong and unique passwords.
- Follow the principle of least privilege.
- Use sudo only when administrative privileges are required.
- Verify group membership after modifying accounts.
- Remove unnecessary user accounts.
- Never publish passwords or sensitive credentials in GitHub.
- Review account data before deleting a user's home directory.

## Results

Successfully demonstrated Linux user account administration, password management, group creation, group membership modification, administrative privilege verification, account removal, and basic authentication troubleshooting.

## Career Development

This lab is part of my hands-on System Administrator training and preparation for the Red Hat Certified System Administrator (RHCSA) certification.

## Lab Status

Completed
