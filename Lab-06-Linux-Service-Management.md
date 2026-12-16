# Lab 06 - Linux Service Management

## Objective
Develop hands-on Linux system administration skills by managing system services using systemd and systemctl in Red Hat Enterprise Linux (RHEL).

## Lab Environment
- Operating System: Red Hat Enterprise Linux 10
- Environment: Virtual Machine
- User Account: linuxadmin
- Service Manager: systemd
- Working Directory: /home/linuxadmin/lab06

## 1. List Running Services

Command:
```bash
systemctl list-units --type=service --state=running
```

Identified active system services running on the Linux operating system.

![Running Services](lab06-01-running-services.png)

## 2. Inspect Firewall Service

Command:
```bash
systemctl status firewalld
```

Verified that the firewall service was active, running, and enabled.

![Firewall Status](lab06-02-firewall-status.png)

## 3. Verify Service Configuration

Commands:
```bash
systemctl is-active firewalld
systemctl is-enabled firewalld
```

Results:
- Runtime status: active
- Startup configuration: enabled

![Service Verification](lab06-03-service-verification.png)

## 4. Inspect CUPS Service

Command:
```bash
systemctl status cups
```

Identified the CUPS printing service and reviewed its operational status, process ID, and resource utilization.

![CUPS Service Status](lab06-04-cups-service-status.png)

## 5. Stop a Service

Commands:
```bash
sudo systemctl stop cups
systemctl is-active cups
```

Successfully stopped the CUPS service and verified its inactive status.

![Service Stopped](lab06-05-service-stopped.png)

## 6. Start a Service

Commands:
```bash
sudo systemctl start cups
systemctl is-active cups
```

Successfully started the CUPS service and verified its active status.

![Service Started](lab06-06-service-start.png)

## 7. Restart a Service

Commands:
```bash
sudo systemctl restart cups
systemctl status cups
```

Successfully restarted the service and verified that it was operational with a new process ID.

![Service Restarted](lab06-07-service-restart.png)

## 8. Disable a Service

Commands:
```bash
sudo systemctl disable cups
systemctl is-enabled cups
```

Disabled automatic startup and verified the disabled configuration.

Disabling a service does not automatically stop a running service. An active socket may also trigger the service.

![Service Disabled](lab06-08-service-disabled.png)

## 9. Enable a Service

Commands:
```bash
sudo systemctl enable cups
systemctl is-enabled cups
```

Restored automatic startup and verified the enabled configuration.

![Service Enabled](lab06-09-service-enabled.png)

## 10. Final Service Verification

Command:
```bash
systemctl status cups
```

Confirmed that the CUPS service was active, running, and enabled.

![Final Service Verification](lab06-10-final-service-verification.png)

## Skills Demonstrated

- Linux service administration
- Systemd and systemctl management
- Service status monitoring
- Firewall service verification
- Starting and stopping services
- Restarting system services
- Managing automatic service startup
- Service troubleshooting
- Privileged command execution using sudo
- Technical documentation

## Key Lessons Learned

- Active indicates that a service is currently running.
- Enabled indicates that a service is configured for automatic activation.
- Stopping a service does not disable automatic startup.
- Disabling a service does not necessarily stop it.
- Service status should be verified after administrative changes.
- Critical security services should remain operational.

## Lab Results

Successfully demonstrated Linux service management using systemctl while maintaining firewall protection and restoring the CUPS service to an active and enabled state.

## Completion Status

Hands-on lab successfully completed.

This lab supports practical Linux System Administrator skill development and Red Hat Certified System Administrator (RHCSA) preparation.
