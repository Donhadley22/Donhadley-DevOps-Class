# DevOps Class — Student Preparation Guide

Welcome to the Donhadley DevOps Class.

This instructor-led virtual training is designed to build from beginner-friendly foundations toward advanced DevOps practices. This repository is a **pre-class preparation guide**: it helps you set up your learning environment, understand the class expectations, and arrive ready to participate.

> Course lessons and demonstrations are delivered during the live class. This repository does not contain the class curriculum, labs, assignments, or weekly modules.

## How to Use This Guide

Complete the preparation steps before your first class. Begin early enough to resolve installation or access problems without missing class time.

If the instructor gives you setup instructions that differ from this guide, follow the instructor's instructions.

## Before Your First Class

### Computer and Internet

For a smooth learning experience, you should have:

- A supported 64-bit Windows, macOS, or Linux computer
- At least 8 GB of RAM; 16 GB is recommended when running containers or virtual machines
- At least 20 GB of available storage
- Hardware virtualization enabled when using WSL 2, Docker Desktop, or VMware
- Permission to install software and restart the computer
- A stable internet connection and reliable power source
- A working microphone or headset
- A quiet, well-lit place to attend the class

If your computer does not meet these recommendations, contact the instructor before installing the tools.

### Accounts and Communication

Before class:

- Create and verify a [GitHub account](https://docs.github.com/en/get-started/onboarding/getting-started-with-your-github-account).
- Enable two-factor authentication on important accounts whenever possible.
- Confirm that you can access the class meeting and messaging platforms.
- Check the class communication channel regularly for announcements or setup changes.
- Create a cloud account only when the instructor asks you to. Some cloud services can generate charges.

Never share passwords, access keys, secret keys, tokens, or private credentials in class chats, screenshots, repositories, or support requests.

## Prepare Your Operating System

### Windows

Install [Windows Subsystem for Linux 2](https://learn.microsoft.com/en-us/windows/wsl/install) and an Ubuntu distribution unless the instructor specifies a different Linux environment.

After installation, restart your computer and confirm that the distribution uses WSL 2:

```powershell
wsl --status
wsl --list --verbose
```

Do not install a particular Ubuntu version unless the instructor requests it. Using the currently supported version offered by WSL is usually the simplest option.

### macOS or Linux

Make sure your operating system is supported and up to date. You should be able to open a terminal and install software using an administrator account or your system's package manager.

### VMware Workstation Pro

Install [VMware Workstation Pro](https://knowledge.broadcom.com/external/article/387947/installing-vmware-workstation-pro.html) **only if the instructor asks you to use a virtual machine**. WSL 2, Docker Desktop, and VMware all use virtualization features, so unnecessary installations can complicate your setup.

## Core Tools

Install the tools appropriate for your operating system. Use the official documentation so that you receive current and secure installation instructions.

| Tool | Why it is needed | Official installation guide |
| --- | --- | --- |
| Git | Version control and working with repositories | [Install Git](https://git-scm.com/install/) |
| Visual Studio Code | Editing code and configuration files | [Set up Visual Studio Code](https://code.visualstudio.com/docs/getstarted/overview) |
| Docker Desktop | Running and managing containers locally | [Windows](https://docs.docker.com/desktop/setup/install/windows-install/) · [macOS](https://docs.docker.com/desktop/setup/install/mac-install/) |
| kubectl | Interacting with Kubernetes clusters | [Install Kubernetes tools](https://kubernetes.io/docs/tasks/tools/) |
| Terraform | Working with infrastructure as code | [Install Terraform](https://developer.hashicorp.com/terraform/install) |
| AWS CLI | Interacting with AWS from a terminal | [Install or update the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) |

### Installation Tips

- Download software only from official or trusted sources.
- Select the correct installer for your operating system and processor architecture.
- Allow installers to add command-line tools to your system PATH when offered.
- Restart your terminal after installing a command-line tool.
- Restart your computer when an installer requests it.
- Do not configure AWS credentials until the instructor provides the appropriate guidance.
- Keep your tools updated, but avoid major upgrades immediately before class.

## Verify Your Setup

Open a new terminal and run the following commands:

```bash
git --version
code --version
docker --version
kubectl version --client
terraform -version
aws --version
```

Each command should return version information instead of a “command not found” or “not recognized” error.

Also open Docker Desktop and confirm that it starts successfully. You do not need to create a Kubernetes cluster or cloud environment before class unless the instructor specifically asks you to.

## Knowledge to Review

You do not need to master these topics before the class. Basic familiarity will make it easier to follow demonstrations and ask useful questions.

- Navigating files and directories from a terminal
- Common commands such as `pwd`, `ls`, `cd`, `mkdir`, `cp`, and `mv`
- The difference between files, directories, absolute paths, and relative paths
- Basic networking terms: IP address, port, DNS, HTTP, and HTTPS
- Basic Git terms: repository, clone, commit, branch, push, and pull
- The general purpose of containers, cloud computing, and infrastructure as code

Start with Ubuntu's [Linux command-line guide for beginners](https://documentation.ubuntu.com/desktop/en/latest/tutorial/the-linux-command-line-for-beginners/) if you are new to terminal commands.

## Class Expectations

### Punctuality and Attendance

- Join scheduled classes on time.
- Notify the instructor or teaching assistant in advance if you will be absent or late.

### Participation

- Take part in discussions and demonstrations.
- Ask questions when something is unclear.
- Take notes and keep a record of useful commands and error messages.
- Minimize distractions and avoid unrelated multitasking during class.

### Respect and Communication

- Treat the instructor and fellow students with respect.
- Use the meeting platform's hand-raise or chat feature appropriately.
- Check the official class communication channel for updates.
- Provide constructive feedback that can improve the learning experience.

### Security and Responsible Practice

- Read commands before running them.
- Do not run commands from untrusted sources.
- Never commit credentials or sensitive information to GitHub.
- Stop and ask for help when a command could delete data or create unexpected cloud costs.

## Getting Technical Help

If a tool does not install or start correctly, contact the instructor before class and include:

- Your operating system and version
- The name and version of the affected tool
- The exact command you ran
- The complete error message
- A screenshot when it helps explain the problem

Remove passwords, tokens, account numbers, email addresses, and other sensitive information before sharing logs or screenshots.

## Readiness Checklist

Before your first class, confirm that:

- [ ] Your GitHub account is active and your email is verified.
- [ ] You can access the class meeting and communication platforms.
- [ ] Your computer, internet connection, microphone, and power source are reliable.
- [ ] The required tools for your operating system are installed.
- [ ] The version-check commands run successfully.
- [ ] WSL 2 is working if you are using Windows.
- [ ] Docker Desktop starts without errors.
- [ ] You can open a terminal and Visual Studio Code.
- [ ] You have reported unresolved setup problems to the instructor.
- [ ] You understand that credentials and other secrets must never be shared publicly.

## Optional: Clone This Repository

You can keep a local copy of this guide:

```bash
git clone https://github.com/Donhadley22/Donhadley-DevOps-Class.git
```

Welcome to the class. Come prepared to participate, experiment, ask questions, and learn.
