*If you have any issues with any of the instructions below, please email Karl at `karl.stolley@gmail.com`*

### 1. Browser: Google Chrome

If you don’t already have Google Chrome, [download it from Google](https://www.google.com/chrome/browser/). We’ll be using Chrome because it has a nice set of built-in developer tools, including a JavaScript console. Chrome also runs the same V8 engine as Node.js, which we’ll also use.

### 2. Text editor: Notepad++

You can download [Notepad++ from its website](http://notepad-plus-plus.org/), but here’s [an easier-to-use direct download link for its `.zip` file](http://download.tuxfamily.org/notepadplus/6.6.3/npp.6.6.3.bin.zip). Once you’ve downloaded the zip file, find the file using Windows. Right-click on the zip file and choose Extract all.... You can extract it right to your desktop for easy finding; you might want to rename the folder to Notepad++.

*Note that Notepad++ is very, very different from the Notepad program that Windows ships with.*

### 2a. Set Up Notepad++

Find the Notepad++ folder you just created on your desktop, and open it and find the `notepad++.exe` file. (Your Windows installation might not show the .exe part of the file name. If not, Google for “show file extensions” and your version of Windows to learn how to show those extensions; it only takes a few clicks.). Double-click the `notepad++.exe` file, and Notepad++ will open. Make the following customizations:

Go to Settings > Preferences. 

* On the New Document pane (select it via the list on the left of the preferences window), choose Unix/OSX for the Line ending.
* On the Tab Settings pane , click the hyperlinked `4` next to Tab Size, and enter `2` in the box that pops up and hit the Enter key.
* Also on the Tab Settings pane, check the box next to Replace by space.

Close the Preferences window using the Close button. You can poke around in Notepad++ more, or exit it and wait for the workshop.

### 3. Version Control System: Git

Download the latest Windows install for Git, including git-bash (a Linux-like terminal emulator for Windows) at http://git-scm.com/downloads

Walk through the setup instructions, then locate the Git icon and double-click it. At the terminal prompt, type `git version` and hit the enter/return key. You should see something like `git version 2.1.0`

### 4. JavaScript Platform: Node.js

Node.js is a server-side JavaScript platform. Download [Node.js](http://nodejs.org/download/) by choosing the **Windows Installer (.exe)** on that page. You’ll choose either 32- or 64-bit. If you’re not sure whether your computer is 32- or 64-bit, you can right-click the Computer icon on your Windows Desktop and look for the `System type` entry under `System`. If you’re still not sure, download the 32-bit version.

Once you’ve downloaded the installer file (it will be called something like `node-v0.10.28-x64.msi`, double-click it and walk through the installer, accepting all of its defaults.

### 4a. Test Node.js

Open the Windows start menu, and type `cmd`. That will pull up a Windows shell. It will have a prompt that looks like `C:\Users\jsmith>` (with your username instead of `jsmith`).

1. At that prompt, `node --version` and press return. It should output a line of text that reads something like `v0.10.28`. If that doesn’t work and you get something like a “command not found” error, try restarting your computer and repeating the steps above.
2. Assuming that Node responded with its version number, we’ll use its package manager, `npm`, to install a small web server. At the `C:\Users\jsmith>` prompt, type

        npm install http-server -g
(Note the space between `http-server` and `-g`.) A bunch of output will fly by, ending with something like

        npm http 200 https://registry.npmjs.org/mkdirp/-/mkdirp-0.0.7.tgz
        npm http 200 https://registry.npmjs.org/ent/-/ent-0.0.7.tgz
        http-server@0.6.1 node_modules\http-server
        ├── opener@1.3.0
        ├── colors@0.6.2
        ├── optimist@0.5.2 (wordwrap@0.0.2)
        ├── portfinder@0.2.1 (mkdirp@0.0.7)
        ├── union@0.3.8 (pkginfo@0.2.3, qs@0.5.6)
        └── ecstatic@0.4.13 (ent@0.0.7, mime@1.2.11, optimist@0.3.7)``

3. Exit the prompt by typing `exit` and hitting return. If that doesn’t work, hold down the Ctrl key and press W.

Congratulations! You’re all set for the class.