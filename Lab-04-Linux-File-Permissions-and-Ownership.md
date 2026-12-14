
# Lab 04 - Linux File Permissions and Ownership

## Lab Overview
- Date: December 14, 2026
- Operating System: Red Hat Enterprise Linux 10
- Environment: Virtual Machine
- Role: Linux System Administrator
- Status: Hands-on lab completed

## Objective
Develop practical Linux system administration skills by managing file permissions, user ownership, and group ownership.

## Tasks Completed
- Created a lab directory.
- Created and renamed files.
- Viewed Linux file permissions.
- Restricted access to a confidential file.
- Verified an existing administrative group.
- Modified file group ownership.
- Changed file ownership to root.
- Verified permission and ownership changes.
- Troubleshot command syntax errors.

## Commands Practiced

| Command | Purpose |
|---|---|
| mkdir | Create directories |
| cd | Change directories |
| pwd | Display current directory |
| touch | Create files |
| mv | Rename files |
| ls -l | Display permissions and ownership |
| chmod | Modify permissions |
| getent | Verify group information |
| chgrp | Change group ownership |
| chown | Change file ownership |
| sudo | Execute privileged commands |

## Final Results

### confidential.txt
- Permissions: 600
- Owner: linuxadmin
- Group: linuxadmin
- Owner has read and write permissions.
- Group and others have no file permissions.

### report.txt
- Permissions: 644
- Owner: root
- Group: itadmins

## Troubleshooting
Corrected an incorrect file extension using the mv command.

Resolved a command-not-found error by correcting ls-l to ls -l.

## Security Concepts
- Principle of least privilege
- File access control
- User and group ownership
- Privileged administration
- Protection of sensitive files

## Screenshots
### Screenshot 1 - Original File Permissions
![Original Permissions](lab04-01-original-permissions.png)
### Screenshot 2 -Modified File Permissions
![Modified Permissions](lab04-02-modified-permissions.png)
### Screenshot 3- File and Group Ownership
![File Ownership](Lab04-File-Ownership.png)


## Conclusion
Successfully practiced Linux file permissions and ownership management in Red Hat Enterprise Linux.

This lab supports my preparation for the Red Hat Certified System Administrator (RHCSA) certification and my career development as a System Administrator.
