# Standard Operating Procedure (SOP)
## Assignment 01: CodeTrack Initial Git Setup (Local Repository)

**Prepared by:** Samkeliso Dube  
**Programme:** DevOps Micro-Internship (DMI) – Cohort 2  
**Assignment:** 01  
**Environment:** Local Ubuntu Linux machine  
**Version control tool:** Git

---

## 1. Introduction

### 1.1 Purpose

This Standard Operating Procedure (SOP) explains how to prepare Git for the **CodeTrack** project. It covers creating a project directory, initializing a local repository, configuring repository-level and user-level Git identity, verifying the configuration, and collecting assignment evidence.

### 1.2 Expected outcome

At the end of this procedure:

- A **CodeTrack** project directory exists on the local machine.
- Git has been initialized inside the project directory.
- The hidden `.git` directory is present.
- Local and global Git names and email addresses are configured.
- The effective identity for the CodeTrack repository has been verified.
- The required technical screenshots have been collected.

**Assignment scope:** This procedure creates a local repository only. Configuring a GitHub remote, setting up GitHub authentication, and pushing to GitHub are not required.

### 1.3 Workflow overview

1. Check that Git is installed.
2. Create or inspect the CodeTrack directory and initialize the repository.
3. Configure and verify the local Git identity.
4. Configure and verify the global Git identity.
5. Verify CodeTrack's effective Git identity and capture the required evidence.

---

## 2. Tools and requirements

### 2.1 Software and resources

| Tool or resource | Purpose |
|---|---|
| Ubuntu Terminal | Run Git and file-system commands |
| Git | Initialize and configure the local repository |
| File system | Store the CodeTrack project |

### 2.2 Prerequisites

Before starting:

- Have the full name and email address you intend to use for Git commits.
- Ensure screenshots do not expose passwords, access tokens, private keys, or other sensitive information.

Check whether Git is installed:

```bash
git --version
```

**Expected result:** Git displays its installed version. If the command is unavailable on Ubuntu, install Git and verify the installation:

```bash
sudo apt update
sudo apt install git
git --version
```

---

## 3. Setup procedure

### Task 1: Create the CodeTrack project and initialize Git

**Objective:** Create the project directory and initialize it as a local Git repository.

#### Step 1: Check for the project directory

First, check whether `CodeTrack` already exists in your current location:

```bash
ls -ld CodeTrack
```

- If the directory exists, inspect its contents before using it. Do not delete or overwrite existing files.
- If it does not exist, create it:

```bash
mkdir CodeTrack
```

#### Step 2: Enter the project directory

```bash
cd CodeTrack
pwd
```

`cd` changes the current directory. `pwd` prints the current path. Confirm that the path ends in `CodeTrack` before continuing.

#### Step 3: Initialize Git

Run this command from inside the `CodeTrack` directory:

```bash
git init
```

`git init` creates the repository metadata in the current directory.

**Expected result:** Git reports that an empty repository has been initialized.

**Evidence – Screenshot 1:** Capture the terminal output showing the `git init` command and its successful initialization message.

![Screenshot 1 – Git initialization inside CodeTrack](../screenshots/W03_A01_T01_Git_Init.png)

#### Step 4: Confirm that the `.git` directory exists

```bash
ls -a
```

`ls` lists directory contents; `-a` includes hidden files and directories.

**Expected result:** The output includes `.git`.

**Evidence – Screenshot 2:** Capture the `ls -a` output with the `.git` directory visible.

![Screenshot 2 – CodeTrack directory listing showing .git](../screenshots/W03_A01_T01_Git_Directory.png)

### 3.1 Understanding the `.git` directory

The `.git` directory stores the repository metadata Git uses to manage the repository and track its history. It is created by `git init`. Deleting it removes the repository's Git metadata, so do not delete it unless you intentionally want to remove Git tracking from the project.

---

### Task 2: Configure Git identity locally

**Objective:** Set a name and email address for the CodeTrack repository only.

**Important:** Make sure your terminal is still inside the `CodeTrack` repository before running these commands. Local configuration is stored in the current repository.

Local settings apply only to this repository. When the same setting is defined locally and globally, the local value takes precedence.

> **Replace the example values below with your own details.**

#### Step 1: Set the local name and email

```bash
git config --local user.name "Your Full Name"
git config --local user.email "your-email@example.com"
```

The `git config` command updates Git settings. The `--local` option stores these values in the current repository's configuration.

#### Step 2: Verify the local settings

```bash
git config --local --list
```

**Expected result:** The output includes the intended `user.name` and `user.email` values.

**Evidence – Screenshot 3:** Capture the output of `git config --local --list`, showing the configured name and email.

![Screenshot 3 – Local Git name and email configuration](../screenshots/W03_A01_T02_Local_Git_Config.png)

---

### Task 3: Configure Git identity globally

**Objective:** Set default Git identity values for repositories belonging to the current Linux user.

Global settings provide defaults for that user's repositories. They do not apply to every Linux user on the machine. A repository's local setting takes precedence over a global setting when both define the same option.

#### Step 1: Set the global name and email

```bash
git config --global user.name "Your Full Name"
git config --global user.email "your-email@example.com"
```

Replace the example values with your own details.

#### Step 2: Verify the global settings

```bash
git config --global --list
```

**Expected result:** The output includes the intended global `user.name` and `user.email` values.

**Evidence – Screenshot 4:** Capture the output of `git config --global --list`, showing the configured global name and email.

![Screenshot 4 – Global Git name and email configuration](../screenshots/W03_A01_T03_Global_Git_Config.png)

#### Step 3: Verify CodeTrack's effective identity

From inside the CodeTrack directory, run:

```bash
git config user.name
git config user.email
```

These commands display the values Git resolves for this repository. If the local and global values differ, the local values are displayed. If they are identical, the output will look the same; that does not mean the precedence rule has changed.

**Evidence – Additional verification:** Capture the output of both commands to show the effective name and email for CodeTrack.

![Additional verification – CodeTrack effective Git identity](../screenshots/W03_A01_T03_CodeTrack_Effective_Identity.png)

---

## Conclusion

After completing this procedure, CodeTrack is initialized as a local Git repository, and its local and global Git identities have been configured and verified. The repository is prepared for the next stage of the project. This assignment does not require a GitHub connection, remote, authentication, or push.
