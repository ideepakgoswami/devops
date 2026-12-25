# Week 1 — Day 1

## 1. What is DevOps?

DevOps is a way of working in which Development (Dev) and Operations (Ops) teams work together to build, test, release and maintain software.

Earlier, developers mainly focused on writing code, while operations teams handled servers and deployments. This separation could cause delays and communication problems. DevOps reduces this gap through collaboration, automation, continuous feedback and shared responsibility.

DevOps is not a single tool. It is a combination of culture, practices and tools.

## 2. CI vs CD

### CI — Continuous Integration

Continuous Integration means developers regularly merge code changes into a shared repository. When code is pushed or a pull request is opened, an automated workflow can fetch the code, install dependencies, run tests and build the application.

The purpose is to find problems early instead of discovering them just before release.

### CD — Continuous Delivery / Continuous Deployment

CD can refer to two related practices:

- **Continuous Delivery:** After automated checks pass, the application is kept ready for release. Production deployment usually requires human approval.
- **Continuous Deployment:** Every change that passes the required checks is automatically deployed to production.

## 3. 7 server commands

These seven commands help us identify the current user, understand the server and Linux distribution, check how long the system has been running, and inspect disk and memory usage. They are useful for basic server checks and troubleshooting.

1. **`whoami` — User information:** Displays the username of the currently logged-in user.
2. **`hostname` — Server name:** Displays the hostname of the machine. It helps identify which server we are connected to.
3. **`uname -a` — Kernel information:** Displays system and kernel details, such as the kernel name, hostname, kernel release, version and hardware architecture.
4. **`head -4 /etc/os-release` — Linux distribution information:** Displays the first four lines of the OS release file, which contains information about the Linux distribution and its version.
5. **`uptime` — System running time:** Shows how long the system or server has been running since its last boot or restart. It also displays logged-in users and load averages.
6. **`df -h` — Disk information:** Shows filesystem disk space, including used and available space, in a human-readable format.
7. **`free -h` — Memory information:** Displays RAM and swap memory information, including total, used and available memory, in a human-readable format.

## 4. Linux folder tree

Linux uses a single directory hierarchy that starts from the root directory `/`.

Unlike Windows, Linux does not normally organise its filesystem using drive letters such as `C:` and `D:`. Different disks and partitions can be mounted at directories within the same hierarchy.

A simplified Linux directory tree:

```text
/
├── bin       - Essential user commands
├── boot      - Boot-related files, such as kernel images
├── dev       - Device files
├── etc       - System configuration files
├── home      - Personal directories of regular users
├── lib       - Essential shared libraries and kernel modules
├── media     - Mount points for removable media
├── mnt       - Temporary mount point
├── opt       - Optional or third-party application software
├── proc      - Virtual filesystem with process and kernel information
├── root      - Home directory of the root user
├── run       - Runtime data since the system started
├── sbin      - System administration commands
├── srv       - Data served by system services
├── sys       - Virtual filesystem with device and kernel information
├── tmp       - Temporary files
├── usr       - Applications, utilities and shared data
└── var       - Variable data such as logs, caches and spool files
```

### Important directories

| Directory | What it is used for |
|---|---|
| `/etc` | Configuration files |
| `/var/log` | System and application logs |
| `/home` | Regular users' personal files |
| `/root` | Root user's home directory |
| `/tmp` | Temporary files |
| `/boot` | Boot-related files |
| `/var` | Data that changes while the system runs |

The exact contents can differ between distributions. On modern Linux systems, some directories such as `/bin` and `/sbin` may be symbolic links to directories under `/usr`.

## 5. What is a DevOps pipeline?

A DevOps pipeline is an automated sequence of steps that takes a code change and moves it towards a release or deployment.

A simple example:

```text
Developer writes code
        |
        v
Push code to GitHub
        |
        v
Continuous Integration (CI)
        |
        v
Build the application
        |
        v
Run automated tests
        |
        v
Package the application
        |
        v
Deploy to staging
        |
        v
Approval (if required)
        |
        v
Deploy to production
        |
        v
Monitor application
        |
        v
Feedback and improvements
```

### Common pipeline stages

1. **Source:** Developer pushes code to a Git repository.
2. **Build:** The application is compiled or packaged.
3. **Test:** Automated tests check whether the code works as expected.
4. **Package:** A release artifact or container image is prepared.
5. **Deploy:** The application is released to staging or production.
6. **Monitor:** Logs, metrics and alerts help identify issues.
7. **Feedback:** Findings are used to improve the next development cycle.

### Example tools used in a pipeline

| Stage | Example tools |
|---|---|
| Source control | Git, GitHub |
| CI/CD automation | GitHub Actions, Jenkins |
| Containers | Docker |
| Container orchestration | Kubernetes |
| Infrastructure as Code | Terraform |
| Monitoring | Prometheus, Grafana |

A pipeline does not have to use all these tools. The tools depend on the project's requirements.

## Day 1 — Key takeaways

- DevOps brings development and operations closer through collaboration and automation.
- CI continuously integrates and validates code changes.
- Continuous Delivery keeps software ready for release; Continuous Deployment releases validated changes automatically.
- Linux starts its directory hierarchy at `/`.
- These seven server commands help identify the logged-in user, hostname, kernel, Linux distribution, uptime, disk space and memory.
- A pipeline automates the journey from a code change to deployment and monitoring.

## Practice tasks

On your Linux VM or lab machine, try each of the seven commands and note what information it displays. Then explore the root directory, configuration directory and system logs directory.

**Learning goal:** Be able to explain what each command tells you and when you would use it during a basic server check.
