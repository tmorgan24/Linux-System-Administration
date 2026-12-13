
# Lab 02 - Linux File Management

## Date Completed
December 13, 2026

## Objective
Develop hands-on Linux file management skills using the Red Hat Enterprise Linux command-line interface.

## Lab Environment
- Host Operating System: Windows 11
- Virtualization Platform: Oracle VirtualBox
- Guest Operating System: Red Hat Enterprise Linux (RHEL)
- User Account: linuxadmin

## Tasks Completed
- Verified the current working directory.
- Wrote text into a file.
- Displayed file contents.
- Created a backup copy of a file.
- Renamed a file.
- Deleted a backup file.
- Viewed file permissions and ownership.
- Listed hidden directory entries.
- Navigated to the parent directory.
- Troubleshot Linux command syntax errors.

## Linux Commands Practiced

| Command | Purpose |
|---|---|
| pwd | Display current working directory |
| ls | List files and directories |
| echo | Display text |
| > | Redirect output into a file |
| cat | Display file contents |
| cp | Copy files |
| mv | Move or rename files |
| rm | Remove files |
| ls -l | Display detailed file information |
| ls -a | Display all files, including hidden entries |
| ls -1 | Display one entry per line |
| cd .. | Navigate to the parent directory |

## Hands-On Exercises

### Write Text Into a File

    echo "I am learning Linux System Administration" > practice.txt

### Display File Contents

    cat practice.txt

### Create a Backup Copy

    cp practice.txt backup.txt
    ls

### Rename the Backup File

    mv backup.txt linuxbackup.txt
    ls

### Delete the Backup File

    rm linuxbackup.txt
    ls

### View File Permissions and Ownership

    ls -l

Observed permissions:

    -rw-r--r--.

The owner has read and write permissions. The group and other users have read-only permissions under the standard permission bits.

### List Hidden Directory Entries

    ls -a

### Navigate to the Parent Directory

    cd ..
    pwd

## Troubleshooting

### Issue 1 - Incorrect Command Syntax

Entered ls-l without a space and received a command-not-found error.

Corrected the command to:

    ls -l

Learned that Linux requires proper spacing between commands and options.

### Issue 2 - Executing a Directory Path

Entered a directory path without a command and received an "Is a directory" error.

Learned that directory paths must be used with appropriate commands, such as:

    cd /home/linuxadmin/Documents

## Results

Successfully demonstrated Linux file management, file copying, renaming, deletion, permission inspection, directory navigation, and basic command-line troubleshooting.

## Career Development

This lab is part of my hands-on System Administrator training and preparation for the Red Hat Certified System Administrator (RHCSA) certification.

## Lab Status

Completed
