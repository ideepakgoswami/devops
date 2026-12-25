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

1. **`whoami` — User information:** Displays the username of the currently logged-in user.
2. **`hostname` — Server name:** Displays the hostname of the machine. It helps identify which server we are connected to.
3. **`uname -a` — Kernel information:** Displays system and kernel details, such as the kernel name, hostname, kernel release, version and hardware architecture.
4. **`head -4 /etc/os-release` — Linux distribution information:** Displays the first four lines of the OS release file, which contains information about the Linux distribution and its version.
5. **`uptime` — System running time:** Shows how long the system or server has been running since its last boot or restart. It also displays logged-in users and load averages.
6. **`df -h` — Disk information:** Shows filesystem disk space, including used and available space, in a human-readable format.
7. **`free -h` — Memory information:** Displays RAM and swap memory information, including total, used and available memory, in a human-readable format.
   <img width="1784" height="716" alt="image" src="https://github.com/user-attachments/assets/29a73bed-20f5-40d9-815d-196bcc5de5ed" />

## 4. Linux folder tree

<img width="892" height="358" alt="Screenshot 2026-12-25 at 11 27 28 PM" src="https://github.com/user-attachments/assets/5db35820-a87f-4b00-bd41-033c82c489c9" />

## 5. What is a DevOps pipeline?

A DevOps pipeline is an automated sequence of steps that takes a code change and moves it towards a release or deployment.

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
