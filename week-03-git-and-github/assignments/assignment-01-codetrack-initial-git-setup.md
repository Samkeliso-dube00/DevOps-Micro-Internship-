# Assignment 1 — CodeTrack: Initial Git Setup (Local Only)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will set up Git correctly on your local machine before starting the CodeTrack project. You will create a local repository and configure your Git identity at both the repository level (local) and the machine level (global). This assignment is local only — you will not push anything to GitHub yet.

---

# Task 1 — Create the CodeTrack Project and Initialize Git

## Goal

Create a `CodeTrack` project folder and initialize it as a Git repository.

### Evidence

#### Screenshot 1 — Output of `git init` inside `CodeTrack` showing "Initialized empty Git repository"

![Git initialization inside CodeTrack](../screenshots/W03_A01_T01_Git_Init.png)

---

#### Screenshot 2 — Output of `ls -a` showing the `.git` folder

![CodeTrack directory listing showing the .git folder](../screenshots/W03_A01_T01_Git_Directory.png)

---

### Notes

**1. What is the `.git` folder, and why does it matter?**

The `.git` folder contains the information Git needs to manage the repository and track changes. It is created when I run `git init`. If I delete it, Git will no longer recognize the project as a repository.

---

# Task 2 — Configure Git Identity Locally (Repository-Only)

## Goal

Set your Git username and email for the `CodeTrack` repository only, using `git config --local`.

### Evidence

#### Screenshot 3 — Output of `git config --local --list` showing your `user.name` and `user.email`

![Local Git name and email configuration](../screenshots/W03_A01_T02_Local_Git_Config.png)

---

# Task 3 — Configure Git Identity Globally

## Goal

Set a global Git username and email for this machine using `git config --global`. Note that CodeTrack's local settings still take priority over these.

### Evidence

#### Screenshot 4 — Output of `git config --global --list` showing your `user.name` and `user.email`

![Global Git name and email configuration](../screenshots/W03_A01_T03_Global_Git_Config.png)

### Additional verification — CodeTrack's effective identity

This screenshot shows the name and email Git uses inside the CodeTrack repository. Repository-level settings take priority over global settings when both are configured.

![CodeTrack effective Git identity](../screenshots/W03_A01_T03_CodeTrack_Effective_Identity.png)

---

# Task 4 — Share Your Git Setup Progress

## Goal

Share your Git setup progress on WhatsApp Status, including your generated DMI leaderboard progress link.

### Evidence

#### Screenshot 5 — Published WhatsApp Status showing your Git setup message and leaderboard progress link

*Pending: Add the published WhatsApp Status screenshot here once it has been captured. The screenshot should show the Git setup update and the DMI leaderboard progress link.*

---

## Personal Reflection

This assignment helped me understand the difference between local and global Git settings. Local settings apply to the CodeTrack repository, while global settings provide defaults for my other repositories. I also learned that the `.git` folder is essential because Git uses it to manage repository information and track changes.

## Conclusion

CodeTrack has been initialized as a local Git repository, and its local and global Git identities have been configured and checked. The screenshots above document the setup. The WhatsApp Status evidence still needs to be added after sharing the progress update. This assignment does not require connecting the repository to GitHub or pushing changes.

## Completion Checklist

- [x] CodeTrack initialized as a Git repository.
- [x] `.git` folder verified.
- [x] Local Git name and email configured and verified.
- [x] Global Git name and email configured and verified.
- [x] CodeTrack's effective identity verified.
- [x] Technical screenshots added.
- [ ] WhatsApp Status shared with the DMI leaderboard progress link.
- [ ] WhatsApp Status screenshot added.

---

