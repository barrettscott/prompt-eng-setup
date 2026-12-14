# Daily Start and Stop

**Bookmark this page.** Use it after you’ve finished the [one-time setup](README.md). [Ready to shut down?](#when-finished)

## Start working

Open Terminal or PowerShell. Copy **one block** for your computer, paste it and press Enter.

**macOS or Linux**

~~~bash
cd ~/courses/prompt-eng
conda activate prompt-eng
jupyter lab
~~~

**Windows PowerShell**

~~~powershell
cd "$env:USERPROFILE\courses\prompt-eng"
conda activate prompt-eng
jupyter lab
~~~

![Keep Terminal running while JupyterLab opens in your browser. The module folders are on the left.](images/daily-lab.svg)

Open your module on the left, then double-click the notebook you want to work on. [Browser didn’t open?](README.md#jupyterlab-didnt-open-in-my-browser)

## When finished

Closing the browser tab leaves the server running. **Save your notebook first.**

![Close the JupyterLab tab, press Ctrl + C twice in the terminal, then run conda deactivate and exit.](images/stop.svg)

In the terminal where you started JupyterLab, press **Ctrl + C twice**, even on a Mac. Wait for the command prompt to return. Then run these two commands in order.

~~~text
conda deactivate
exit
~~~

Next time, [start with the three commands](#start-working). You only create the environment once.

[Back to the setup guide](README.md) · [Troubleshooting](README.md#troubleshooting)
