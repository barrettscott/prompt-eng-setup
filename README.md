# Prompt Engineering Course Setup Guide

Use this guide to run the course notebooks on your own computer. By the end, you’ll have JupyterLab open in your browser with the first notebook ready to run.

**Already set up?** Open [Daily Start](DAILY-START.md) for the three commands you’ll use each time.

If you’re only watching the videos or using a lab inside Udemy, you can skip local setup. You won’t need an OpenAI API key for the steps on this page.

## Follow along with the videos

Keep this page open beside the video. Copy the commands from here and paste them into your terminal.

| Video | Where to follow along |
| --- | --- |
| 1 · Get the Course Files | [Open your terminal](#step-1-open-your-terminal) and [download the files](#step-2-download-course-materials) |
| 2 · Install Conda | [Check whether you already have Conda](#step-3-install-conda) |
| 3 · Create the Environment and Launch JupyterLab | [Create the environment](#step-4-create-your-course-environment) and [open JupyterLab](#step-5-launch-jupyterlab) |
| 4 · Daily Start and Stop | [Shut down and start again](DAILY-START.md) |

**Before you begin**, follow Steps 1–5 in order. You’ll need an internet connection for the downloads. You can pause the video while the packages install.

## Step 1: Open Your Terminal

![Mac — press Command + Space, type Terminal and press Return. Windows — press the Windows key, type PowerShell and press Enter. Linux — open Terminal from your applications menu.](images/open-terminal.svg)

Leave that window open. When you see separate command blocks, use only the one for your computer.

## Step 2: Download Course Materials

Go back to the setup lesson in Udemy. Open **Resources** and choose **prompt-eng.zip**. The other link, **Course Setup Guide**, brings you back here.

![In the Udemy Resources menu, Course Setup Guide opens this page and prompt-eng.zip downloads the files.](images/resources.svg)

### Check Downloads

![The Downloads folder should contain prompt-eng.zip.](images/downloads.svg)

If your browser saved `prompt-eng.zip` somewhere else, move it to **Downloads** before running the commands below.

### Put the files in your course folder

If you already have a working copy in `courses/prompt-eng`, keep it. Skip the extraction commands and [check for Conda](#step-3-install-conda).

Copy the whole block for your computer, paste it into the terminal and press Enter. This creates a folder called `courses` in your home folder, unpacks the ZIP and takes you into `prompt-eng`.

**macOS or Linux**

```bash
mkdir -p ~/courses
cd ~/courses
unzip ~/Downloads/prompt-eng.zip
cd prompt-eng
```

**Windows PowerShell**

```powershell
cd "$env:USERPROFILE"
mkdir -Force courses
cd courses
Expand-Archive -Path "$env:USERPROFILE\Downloads\prompt-eng.zip" -DestinationPath .
cd prompt-eng
```

### Check your folder

List the files in your current folder. Use the command for your computer.

**macOS or Linux**

```text
ls
```

**Windows PowerShell**

```powershell
dir
```

Look for **six module folders** and **`environment.yml`** together. Other files may be present too.

![Your home folder contains courses, then prompt-eng. Inside prompt-eng are M01_Setup through M06_Function_Calling and environment.yml.](images/course-folders.svg)

See another `prompt-eng` folder instead? [Check where the ZIP was unpacked](#conda-cant-find-environmentyml).

## Step 3: Install Conda

Conda sets up Python and the packages for this course. Check for it before installing anything.

```text
conda --version
```

![Example of conda --version returning conda 25.11.1.](images/conda-version.svg)

**See a version number?** You already have Conda. Your number can differ from the one in the video. [Go to Step 4](#step-4-create-your-course-environment).

**Command not found or not recognized?** If you installed Conda before, [check your terminal](#my-terminal-cant-find-conda) first.

### Install Miniconda if needed

Miniconda includes Conda. Follow the download and installation instructions for your computer.

[Miniconda for Linux](https://www.anaconda.com/docs/getting-started/miniconda/install/linux-install)  ·  [Miniconda for Windows](https://www.anaconda.com/docs/getting-started/miniconda/install/windows-gui-install)  ·  [Miniconda for macOS](https://www.anaconda.com/docs/getting-started/miniconda/install/mac-gui-install)

**When the installer finishes**

| Your computer | What to do next |
| --- | --- |
| **Linux** | Allow the installer to initialize your shell. Close Terminal and reopen it. |
| **Windows** | Set up **PowerShell** from **Anaconda Prompt** as shown below. |
| **Mac** | Quit Terminal completely and reopen it. |

**Windows only** · Open **Anaconda Prompt** from Start. Run the first command there.

![Run conda init powershell in Anaconda Prompt. Then reopen PowerShell to run conda --version.](images/windows-shells.svg)

~~~text
conda init powershell
~~~

**All platforms** · Check the version in your reopened terminal. On Windows, use **PowerShell**.

```text
conda --version
```

Once you see a version number, continue.

## Step 4: Create Your Course Environment

### Go to the course folder

A new terminal window may open in your home folder. Use the command for your computer to get back to `prompt-eng`.

**macOS or Linux**

```bash
cd ~/courses/prompt-eng
```

**Windows PowerShell**

```powershell
cd "$env:USERPROFILE\courses\prompt-eng"
```

Run `ls` on macOS or Linux, or `dir` in Windows PowerShell. You should see `environment.yml` in the list. That file tells Conda which version of Python and which packages to install.

### Create the environment once

Use this same command on all three platforms.

```text
conda env create -f environment.yml
```

The `-f` tells Conda to read the file that follows it. If Conda asks for confirmation, review the prompt before you continue.

![Conda reads environment.yml to install Python to run your code, JupyterLab to open notebooks in a browser, and the OpenAI Python SDK to make API calls.](images/environment-contents.svg)

Wait for the command prompt to return before continuing.

### Activate it and check

```text
conda activate prompt-eng
```

Now list your environments.

```text
conda env list
```

Look for the **asterisk** on the **`prompt-eng`** row. That’s the active environment. The paths on your computer will be different.

![Example terminal output with an asterisk beside prompt-eng.](images/active-environment.svg)

## Step 5: Launch JupyterLab

```text
jupyter lab
```

JupyterLab opens in a **browser tab**. Leave Terminal or PowerShell open while you work.

In the file browser on the left, double-click **M01_Setup**.

![JupyterLab in a browser tab with the M01_Setup folder outlined on the left and the Launcher on the right.](images/jupyterlab-browser.png)

Double-click **M01A_Setup_Test.ipynb**. You’ll see **M01A: Setup Test** on the right.

![M01A_Setup_Test.ipynb selected in the file browser, with the M01A Setup Test notebook open on the right.](images/setup-notebook.png)

**You’re ready for M01A.** Run the setup test with that lesson. M01B walks you through setting up an OpenAI API key if you plan to make API calls locally.

### Before you close the terminal

Open [Daily Start and Stop](DAILY-START.md) and bookmark it. Video 4 shows how to stop JupyterLab and start it again next time.

## Troubleshooting

### My terminal can't find Conda

Close and reopen your terminal. On Windows, try `conda --version` in **Anaconda Prompt**. If it works there, run `conda init powershell` there, then reopen PowerShell. On Mac or Linux, check the shell initialization step in the [installation instructions](#step-3-install-conda).

### Conda can't find environment.yml

Run `ls` on macOS or Linux, or `dir` in Windows PowerShell. Look for `environment.yml` beside the module folders.

![If you see another prompt-eng folder, look inside it. In the course folder, M01_Setup and environment.yml appear together.](images/nested-folder.svg)

If you see another `prompt-eng` folder, look inside it. The setup and daily commands expect `courses/prompt-eng/environment.yml` in your home folder. Check the [folder layout](#check-your-folder), then [return to the course folder](#step-4-create-your-course-environment).

### The environment already exists

Run `conda env list`. If `prompt-eng` is listed, [activate it](#activate-it-and-check) and try the setup test. You only need to create the environment once.

### JupyterLab didn't open in my browser

Leave the terminal open. Find the local address that Jupyter printed and open it in a browser on the same computer. Keep the full address private.

### A notebook can't import a package

Check that you launched JupyterLab from the active `prompt-eng` environment. If you’re unsure, [stop JupyterLab and start it again](DAILY-START.md), then run the setup test.

If you still need help, share the command and error in the course Q&A. Remove personal paths, API keys and tokens first.
