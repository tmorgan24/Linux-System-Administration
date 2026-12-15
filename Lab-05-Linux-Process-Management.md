# Lab 05 - Linux Process Management

## Lab Overview

- Date: December 15, 2026
- Operating System: Red Hat Enterprise Linux 10
- Environment: Virtual Machine
- Role: Linux System Administrator (Home Lab)
- Status: Hands-on lab completed

## Objective

Develop practical Linux system administration skills by monitoring system resources, managing running processes, controlling foreground and background jobs, terminating processes safely, and modifying CPU scheduling priorities.

## Tasks Completed

- Created a dedicated lab directory.
- Viewed running Linux processes.
- Monitored CPU and memory utilization.
- Checked system uptime and load averages.
- Created and identified background processes.
- Managed foreground and background jobs.
- Suspended and resumed processes.
- Safely terminated processes.
- Modified process nice values.
- Verified successful process cleanup.

## Commands Executed

### 1. Lab Environment Setup

```bash
cd ~
mkdir lab05
cd lab05
pwd
```

### 2. System Monitoring

```bash
ps
ps aux
top
free -h
uptime
```

### 3. Background Process Management

```bash
sleep 3600 &
jobs
pgrep sleep
ps -p 4351
```

### 4. Foreground and Background Job Control

```bash
fg %1
```

Pressed Ctrl + Z to suspend the process.

```bash
jobs
bg %1
jobs
```

### 5. Safe Process Termination

```bash
ps -p 4351
kill 4351
jobs
ps -p 4351
```

### 6. Process Priority Management

```bash
nice -n 10 sleep 3600 &
ps -o pid,ni,comm -C sleep
renice 15 -p 4406
ps -o pid,ni,comm -C sleep
```

### 7. Final Process Cleanup

```bash
ps -p 4406
kill 4406
jobs
ps -p 4406
```

## Results

- Successfully monitored CPU and memory utilization.
- Total system memory: 3.6 GiB.
- Available memory: 2.1 GiB.
- Total swap: 3.9 GiB.
- Swap usage: 0 bytes.
- Successfully managed background process PID 4351.
- Successfully suspended and resumed a process.
- Successfully terminated process PID 4351.
- Changed process PID 4406 nice value from 10 to 15.
- Successfully terminated process PID 4406.
- Verified no remaining background jobs in the current shell.

## Skills Demonstrated

- Linux command-line administration
- System performance monitoring
- CPU and memory monitoring
- Process identification
- Foreground and background job management
- Linux process signals
- CPU scheduling priority management
- System troubleshooting
- Safe process termination

## Screenshots

### System Monitoring

![System Monitoring](lab05-01-system-monitoring.png)

### Background Process

![Background Process](lab05-02-background-process.png)

### Process Job Management

![Process Job Management](lab05-03-process-job-management.png)

### Process Termination

![Process Termination](lab05-04-process-termination.png)

### Process Priority Management

![Process Priority](lab05-05-process-priority.png)

### Final Process Cleanup

![Process Cleanup](lab05-06-process-cleanup.png)

## Conclusion

Successfully completed hands-on Linux process management training using Red Hat Enterprise Linux 10. This lab strengthened my practical skills in system monitoring, process troubleshooting, job control, resource management, and safe process termination as part of my Linux System Administrator and RHCSA preparation.
