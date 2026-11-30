# STANDARD OPERATING PROCEDURE (SOP)
## Assignment 01: CodeTrack Initial Git Setup (Local Repository)

**Prepared by:** Samkeliso Dube  
**Programme:** DevOps Micro-Internship (DMI) - Cohort 2  
**Assignment:** 01  
**Environment:** Local Ubuntu Linux machine  
**Version Control Tool:** Git  

---

## 1. Introduction

### 1.1 Purpose

This Standard Operating Procedure (SOP) documents how to prepare Git for the **CodeTrack** project. It covers creating a project directory, initializing a local repository, setting repository-level and user-level Git identity, verifying the configuration, and collecting assignment evidence.

### 1.2 Expected Outcome

At the end of this procedure:

- A **`CodeTrack`** project directory exists on the local machine.
- Git has been initialized inside the project directory.
- The hidden `.git` directory is present.
- Local and global Git names and email addresses are configured.
- The effective identity for the CodeTrack repository has been verified.
- Required technical screenshots have been collected.

**Assignment scope:** This procedure creates a local repository only. A GitHub remote, authentication, and push are not required.

### 1.3 Workflow Overview

1. Check that Git is installed.
2. Create the CodeTrack directory and initialize the repository.
3. Configure and verify the local Git identity.
4. Configure and verify the global Git identity.
5. Capture the required technical screenshots.

---

## 2. Tools and Requirements

### 2.1 Software and Resources

| Tool or resource | Purpose |
|---|---|
| Ubuntu Terminal | Run Git and file-system commands |
| Git | Initialize and configure the local repository |
| File system | Store the CodeTrack project |
| WhatsApp | Share assignment progress as a Status |
| DMI leaderboard | Provide the learner's progress link |

### 2.2 Prerequisites

Before starting:

- Have the full name and email address to use for Git commits.
- Have access to your own DMI leaderboard progress link.
- Ensure screenshots do not expose passwords, access tokens, private keys, or other sensitive information.

Check whether Git is installed:

```bash
git --version
```

**Expected Result:** Git displays its installed version. If the command is unavailable on Ubuntu, install Git and check again:

```bash
sudo apt update
sudo apt install git
git --version
```

---

## 3. Setup Procedure

### Task 1: Create the CodeTrack Project and Initialize Git

**Objective:** Create the project directory and initialize it as a local Git repository.

#### Step 1: Create the project directory

```bash
mkdir CodeTrack
```

`mkdir` creates the directory named `CodeTrack`. If it already exists, inspect it before continuing; do not create a duplicate or remove existing files without checking them.

#### Step 2: Enter the project directory

```bash
cd CodeTrack
pwd
```

`cd` changes the current directory. `pwd` prints the current path.

#### Step 3: Initialize Git

```bash
git init
```

`git init` creates the repository metadata in the current directory.

**Expected Result:** Git reports that an empty repository has been initialized.

![Git initialization](../screenshots/W03_A01_T01_Git_Init.png)

---

#### Step 4: Confirm that the `.git` directory exists

```bash
ls -a
```

`ls` lists directory contents; `-a` includes hidden files and directories.

**Expected Result:** The output includes `.git`.

![Git directory listing](../screenshots/W03_A01_T01_Git_Directory.png)


### 3.1 Understanding the `.git` Directory

The `.git` directory stores the repository metadata Git uses to track changes and manage the repository's history. Do not delete it unless you intentionally want to remove the repository's Git metadata.

---

### Task 2: Configure Git Identity Locally

**Objective:** Set a name and email for the CodeTrack repository only.

Local settings apply to this repository and take precedence over global settings when both are configured. 

> ***Replace the example values below with your own details.***

#### Step 1: Set the local name and email

```bash
git config --local user.name "Your Full Name"
git config --local user.email "your-email@example.com"
```

**`git config`** updates Git settings. The `--local` option stores these values for the current repository.

#### Step 2: Verify the local settings

```bash
git config --local --list
```

**Expected Result:** The output includes the intended `user.name` and `user.email` values.

![Local Git configuration](../screenshots/W03_A01_T02_Local_Git_Config.png)

---

### Task 3: Configure Git Identity Globally

**Objective:** Set default Git identity values for repositories belonging to the current Linux user.

#### Step 1: Set the global name and email

```bash
git config --global user.name "Your Full Name"
git config --global user.email "your-email@example.com"
```

Replace the example values with your own details. The `--global` option applies to the current Linux user's repositories. It does not change settings for other operating-system users. A repository's local setting takes precedence when both scopes define the same option.

#### Step 2: Verify the global settings

```bash
git config --global --list
```

**Expected Result:** The output includes the intended global `user.name` and `user.email` values.

---

![Global Git configuration](../screenshots/W03_A01_T03_Global_Git_Config.png)

---

#### Step 3: Verify CodeTrack's effective identity

From inside the CodeTrack directory, run:

```bash
git config user.name
git config user.email
```

These commands display the values Git will use in this repository. If local and global values differ, the local values should be displayed.

![CodeTrack effective Git identity](../screenshots/W03_A01_T03_CodeTrack_Effective_Identity.png)

---

## Conclusion

After completing this procedure, CodeTrack is set up as a local Git repository, and both local and global Git identities have been configured and verified. The repository is ready for the next stage of the project; no GitHub connection or push is needed for this assignment.

