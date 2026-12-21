
# Lab 07 - Linux Package Management

## Objective

Demonstrate hands-on Linux package management using DNF and RPM on Red Hat Enterprise Linux 10.

## Lab Environment

- Operating System: Red Hat Enterprise Linux 10
- Environment: Virtual Machine
- User Account: linuxadmin
- Package Managers: DNF and RPM
- Lab Directory: /home/linuxadmin/lab07
- Date Completed: December 21, 2026

## 1. Software Repository Management

Displayed the enabled software repositories using:

```bash
dnf repolist
```

Verified the RHEL 10 BaseOS and AppStream repositories.

![Software Repositories](lab07-01-software-repositories.png)

## 2. List Installed Packages

Displayed the software packages currently installed on the Linux system.

```bash
dnf list installed
```

![Installed Packages](lab07-02-installed-packages.png)

## 3. Search for Software Packages

Searched the package repositories for the tree utility.

```bash
dnf search tree
```

![Package Search](lab07-03-package-search.png)

## 4. Display Package Information

Retrieved detailed package information, including version, architecture, repository, license, and description.

```bash
dnf info tree
```

Queried installed packages using RPM.

```bash
rpm -q nano
rpm -q nmap
```

Confirmed that Nano was installed and Nmap was not installed before the installation exercise.

![Package Information](lab07-04-package-information.png)

## 5. Install Software Packages

Installed Nmap from the RHEL 10 AppStream repository using administrative privileges.

```bash
sudo dnf install nmap
```

Reviewed the transaction summary, imported the Red Hat GPG signing keys, and successfully completed the installation.

![Package Installation](lab07-05-package-installation.png)

## 6. Verify Package Installation

Verified the installed package and confirmed the application version.

```bash
rpm -q nmap
nmap --version
```

Results:

- Package: nmap-7.92-5.el10.x86_64
- Nmap Version: 7.92
- Installation Status: Successful

![Package Verification](lab07-06-package-verification.png)

## 7. Remove Software Packages

Removed Nmap using DNF.

```bash
sudo dnf remove nmap
```

Verified that the package was successfully removed.

```bash
rpm -q nmap
```

Result:

package nmap is not installed

Approximately 24 MB of installed disk space was freed.

![Package Removal](lab07-07-package-removal.png)

## 8. Review DNF Transaction History

Reviewed the system's package management transaction history.

```bash
sudo dnf history
```

Verified the following transactions:

- Transaction ID 2: Installed Nmap
- Transaction ID 3: Removed Nmap

![DNF History](lab07-08-dnf-history.png)

## 9. Audit Individual Transaction Details

Examined detailed information about the Nmap installation transaction.

```bash
sudo dnf history info 2
```

Verified:

- Transaction ID: 2
- User: linuxadmin
- Return Code: Success
- Command: install nmap
- Transaction Duration: 3 seconds
- Repository: RHEL 10 AppStream

![DNF Transaction Details](lab07-09-dnf-transaction-details.png)

## Troubleshooting

An initial installation attempt failed because the package name was incorrectly entered as namap.

The spelling was corrected to nmap, and the installation completed successfully.

This demonstrated basic command-line troubleshooting and error resolution.

## Skills Demonstrated

- Linux software repository management
- DNF package management
- RPM package queries
- Software package discovery
- Software installation and removal
- Package version verification
- GPG signing key management
- Transaction history auditing
- Command-line troubleshooting
- Technical documentation

## Real-World System Administration Applications

Linux System Administrators use package management to maintain enterprise servers, deploy approved software, remove unnecessary applications, and audit system changes.

These skills support enterprise system maintenance, security compliance, change management, and operational troubleshooting.

## Conclusion

Successfully completed hands-on Linux package management exercises using DNF and RPM on Red Hat Enterprise Linux 10.

This lab demonstrated foundational Linux System Administrator skills and supports preparation for the Red Hat Certified System Administrator (RHCSA) certification.

**Lab Status: Completed**
