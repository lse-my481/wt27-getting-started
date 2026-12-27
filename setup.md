# MY481 — Setting up your computer

In this course, you will write Python code in **VS Code** inside a container. A **container** is a self-contained Linux system that runs on your laptop and has all the course software installed. The course provides the container, which is hosted on GitHub. However, before you can use the container, you have to install four programs on your laptop. We will cover how containers work later in the course. For now, you only need to follow these steps.

**Complete this entire set up guide before Week 1 of winter term**. Step 9 of this guide is a "set up test" that you should run as instructed. If everything is set up correctly, the set up test will report **`ALL CHECKS PASSED`**.

> [!IMPORTANT]
> Step 7 downloads the course container, about 1.8 GB, which takes about 7 GB of space once installed. Check that you have at least 30 GB free before you start. Do the download on a fast connection, such as LSE's Wi-Fi, and allow at least 30 minutes for it to complete.

> [!CAUTION]
> This guide is written for macOS and Windows. You are welcome to use Linux, but we have not tested the setup on it, so you will need to adapt the steps to your own system. If you get stuck, ask us and we will help where we can.

## What you will set up

You will install four programs on your laptop:

1. **VS Code**: the editor in which you write and run code.
2. **Docker Desktop**: runs the course container.
3. **Git**: receives course materials and saves your work to GitHub, using the GitHub account you created in [step 1 of Getting started](README.md#1-create-your-course-github-account).
4. **Ollama**: runs language models on your laptop.

You will then add one extension to VS Code, and open the course container for the first time.

## If something goes wrong

1. Read the complete error message.
2. Search the web for the exact error or ask an AI assistant. Include your operating system and the step you are following.
3. Read suggested commands before running them. Be cautious if they conflict with the software specified in this guide.

> [!TIP]
> If you are still stuck after making a reasonable attempt, ask for help and include the exact error message and what you have already tried. You can email any member of the course teaching team or attend their office hours.

## Step 1 — Install VS Code

Download and install [VS Code](https://code.visualstudio.com/download) for your operating system. Open it once to confirm that it starts.

## Step 2 — Test the VS Code integrated terminal

The [command line](https://en.wikipedia.org/wiki/Command-line_interface) is a way of controlling your computer by typing commands into a "terminal". You will use it a few times later in this guide, but you do not need any previous experience.

You will use the integrated terminal built into VS Code. To open it in VS Code, select **Terminal → New Terminal** in VS Code's menu bar. A panel will open at the bottom of the window.

You can test that the command line works by clicking into the Terminal panel and typing the following and pressing enter:

```text
echo "Hello"
```

This command prints the word Hello.

> [!NOTE]
> The text above is in a different monospaced font. We will use this font throughout the course to indicate code, commands, files, folders or error messages. You should read more about this in the computational foundations materials.

## Step 3 — Install Docker Desktop

Docker Desktop runs containers on your laptop. It is free for students. Docker must be running whenever you do work for the course.

### macOS

1. Download [Docker Desktop](https://www.docker.com/products/docker-desktop/). Choose **Apple silicon** if your Mac has an M-series chip (Apple menu → **About This Mac** shows "Chip: Apple M…"), and **Intel** otherwise.
2. Open the downloaded file and drag Docker into **Applications**.
3. Open Docker from **Applications**. Accept the terms. When it asks you to sign in, you can skip this; you do not need a Docker account.
4. Wait until the whale icon in the menu bar stops moving. Docker is then running.

> [!TIP]
> **OrbStack** is a lighter alternative to Docker Desktop on Apple silicon Macs. It starts faster and uses less memory. If you prefer it, install [OrbStack](https://orbstack.dev/) in place of Docker Desktop and open it once. Everything else in this guide is the same. Do not install both.

### Windows

1. Download [Docker Desktop](https://www.docker.com/products/docker-desktop/) for Windows and run the installer.
2. When the installer asks, keep **Use WSL 2** ticked. WSL 2 is the part of Windows that runs Linux, which the container needs.
3. Restart your computer when the installer asks you to.
4. Open Docker Desktop. Accept the terms. When it asks you to sign in, you can skip this; you do not need a Docker account.
5. Wait until Docker Desktop says that the engine is running.

If Docker Desktop says that virtualisation is turned off, turn it on in your computer's BIOS or UEFI settings: search the web for your laptop model and "enable virtualization".

## Step 4 — Install Git and Ollama

Install each of these from its official website. Accept the default settings unless this guide says otherwise.

| Software | Download | Purpose |
|---|---|---|
| **Git 2.30 or later** | [Git](https://git-scm.com/downloads) | Manages course materials and your work |
| **Ollama** | [Ollama](https://ollama.com/download) | Runs language models on your laptop |

### macOS

- **Git:** you may already have it. In the VS Code terminal, run `git --version`. If it prints version 2.30 or later, Git is ready. If it prints an older version, update macOS (**System Settings → General → Software Update**), which also updates Git. If macOS asks to install the "command line developer tools", select **Install**; these include Git.
- **Ollama:** download the app, drag it into **Applications**, and open it once. Accept its offer to install the command-line tool. Ollama then runs in the background, with a llama icon in the menu bar.

### Windows

- **Git:** use the installer linked in the table, and accept every default setting.
- **Ollama:** use the installer linked in the table. Open Ollama once after installing; it then runs in the background, with a llama icon in the system tray.

### Restart VS Code

**Quit VS Code completely and reopen it**, so that it finds the new software. (On macOS use **Code → Quit Visual Studio Code**; on Windows close every VS Code window.)

## Step 5 — Install the Dev Containers extension

Extensions add features to VS Code. The **Dev Containers** extension lets VS Code open a folder inside the course container.

In VS Code, select **View → Extensions**. Type **Dev Containers** in the search box at the top, select the one published by **Microsoft**, and click **Install**.

This is the only extension you need to install. The extensions for Python, notebooks and Quarto are installed inside the container, automatically, the first time it opens.

## Step 6 — Create your course folder

In this step, you will create one folder on your laptop for everything in this course. We call it your **course folder**, and it is named `LSE-MY481-WT27`. It will contain this guide's files and, each week, a new folder with that week's materials. You will create it in your **home folder**, the folder on your laptop that has your user name.

First, go to your home folder. In the VS Code terminal, run:

```text
cd ~
pwd
```

**Stop and check the output from `pwd` before continuing.** It must show your home folder:

- **macOS:** `/Users/<your-user-name>`
- **Windows:** `C:\Users\<your-user-name>`
- **Linux:** `/home/<your-user-name>`

If it shows another location, do not create the course folder.

Then create the course folder and move into it:

```text
mkdir LSE-MY481-WT27
cd LSE-MY481-WT27
```

If `mkdir` says that the folder already exists, that is fine; do not create a second course folder.

> [!WARNING]
> Do not place the course folder inside iCloud, OneDrive, Dropbox or Google Drive. Cloud syncing can corrupt Git repositories. On macOS, Desktop and Documents are often synced to iCloud; on Windows, they are often synced to OneDrive.

Now download this guide's repository into the course folder using this command:

```text
git clone https://github.com/lse-my481/wt27-getting-started.git
```

Each week, you will download that week's materials into the course folder in the same way. It will come to look like this:

```text
LSE-MY481-WT27/
├── wt27-getting-started/
├── wt27-week01-<username>/
├── wt27-week02-<username>/
└── ...
```

**Always open one week's folder in VS Code**, such as `wt27-week01-<username>`, not the main course folder. Each week's folder contains the instructions VS Code needs to start the container.

> [!IMPORTANT]
> **Sync all your work to GitHub every time you work on this course.** Syncing copies your work from your laptop to GitHub, so that you do not lose it if something happens to your laptop. It does not happen automatically: you have to do it yourself. We will show you how and help you get into the habit from Week 1, but you need to be intentional about it. You sync from a terminal on your laptop, and you can do it while the container is open. The primer (Step 10) explains how.

## Step 7 — Open the course container

1. Make sure Docker is running (Step 3).
2. In VS Code, select **File → Open Folder…**, go to `LSE-MY481-WT27`, select `wt27-getting-started` and click **Open**. If VS Code asks **"Do you trust the authors of the files in this folder?"**, click **Yes, I trust the authors**.
3. A message appears in the bottom right: **"Folder contains a Dev Container configuration file. Reopen folder to develop in a container."** Click **Reopen in Container**.

   If the message does not appear, or disappears before you click it, open the Command Palette (**View → Command Palette…**, or `Cmd`+`Shift`+`P` on macOS, `Ctrl`+`Shift`+`P` on Windows), type **Dev Containers: Reopen in Container** and select it.
4. VS Code reopens. The first time, it downloads the course container, which takes a while. Click **show log** in the bottom right if you want to watch it.

When it is ready, the bottom-left corner of VS Code shows **Dev Container: MY481**.

Open a terminal (**Terminal → New Terminal**). This terminal now runs inside the container: its prompt begins `student@my481`. To open a terminal on your laptop while the container is open, open the Command Palette and select **Terminal: Create New Integrated Terminal (Local)**. To leave the container, select **File → Close Remote Connection**.

> [!NOTE]
> **Claude Code and Codex**
>
> The course container also includes Claude Code and Codex, coding agents made by Anthropic and OpenAI. They are included for convenience, so that you can practise using a coding agent safely inside a container if you want to. You do not need to set them up or use them, and whether you use them does not affect your marks. To use them, sign in with a personal subscription of your own, if you have one: the course does not pay for them, and your course OpenRouter key must not be used with them.

## Step 8 — Tell Git who you are

Git records a name and an email address with every version you save. Set them once, inside the container, which keeps them from week to week. This does not change the Git settings on your laptop.

In the container's terminal, whose prompt begins `student@my481`, run these two commands, with your course GitHub username and your GitHub no-reply address. Do not use your real name or your LSE email address: both are saved in every version, and your course account is anonymous. To find your no-reply address, open <https://github.com/settings/emails>, logged in as your course GitHub account, and turn on **Keep my email addresses private**. The page then shows an address ending in `@users.noreply.github.com`.

```text
git config --global user.name "LSE-XXXXX-2627"
git config --global user.email "your-no-reply-address"
```

## Step 9 — Run the setup test

1. Make sure Ollama is running on your laptop (the llama icon is in your menu bar or system tray; if not, open the Ollama app).
2. In VS Code, still in the container, click `setup-test.qmd` in the file list to open it.
3. Press `Cmd`+`Shift`+`K` on macOS or `Ctrl`+`Shift`+`K` on Windows to preview the file. You can also click the **Preview** icon, a small page at the top right of the editor. If neither works, wait a minute for the extensions to finish installing, then reopen the file.

After a few seconds, a page opens beside the file with output beneath every section, including a small scatterplot.

The final section should say **`ALL CHECKS PASSED`**.

From now on, opening a week's folder in VS Code starts the container in a few seconds: the download happens only once.

## Step 10 — Work through the computational foundations primer

The primer is a file called `my481-computational-foundations.qmd`. You read it in VS Code and run its code as you go. Allow a few hours if the material is new to you, and skim whatever you already know.

1. Open the container, if it is not open already. Make sure Docker is running, then in VS Code select **File → Open Folder…**, open `wt27-getting-started` and click **Reopen in Container**. The bottom-left corner should show **Dev Container: MY481**.
2. In the file list on the left, click `my481-computational-foundations.qmd`.
3. Read from the top. When you see **Run Cell** above a block of code, click it to run that code. The output appears in a panel beside the file.
4. Some blocks have no **Run Cell** above them. If one contains commands to try, such as `pwd`, type them into the terminal (**Terminal → New Terminal**).

You do not have to finish in one sitting. When you come back, repeat these steps and run the code again from the top, because Python does not remember what you ran last time.
