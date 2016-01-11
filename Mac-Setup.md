*If you have any issues with any of the instructions below, please email Karl at `karl.stolley@gmail.com`*

### 1. Browser: Google Chrome

If you don’t already have Google Chrome, [download it from Google](https://www.google.com/chrome/browser/). We’ll be using Chrome because it has a nice set of built-in developer tools, including a JavaScript console. Chrome also runs the same V8 engine as Node.js, which we’ll also use.

### 2. Text editor: TextWrangler

If you don’t already have a text editor that you prefer that handles things like syntax highlighting, customizable tabs, etc., you can either download TextWrangler [from the App Store](https://itunes.apple.com/us/app/textwrangler/id404010395?mt=12) or directly [from Bare Bones Software](http://www.barebones.com/products/textwrangler/download.html) (click the Download link next to **Disk Image**).

### 2a. Set Up TextWrangler

Find the icon for TextWrangler or hunt it down with Mac’s spotlight search. Open the application, and make a few custom configurations.

Go to TextWrangler > Preferences, and choose the Editor Defaults icon in the lefthand pane of the Preferences window: 

* Put a checkmark next to Auto-expand tabs
* Set the Default font: to Monaco - 14
* Set Tab width: to 2

Then, choose the Text Files icon in the lefthand pane of the Preferences window (you may have to scroll down):

* Put a checkmark next to Ensure file ends with a line break
* Put a checkmark next to Strip trailing whitespace

Close the Preferences window. You can poke around in TextWrangler more, or close it and wait for the workshop.

### 3. Node.js and Git

These instructions will help you set up your Mac for professional-grade development.

#### i. Xcode (Optional)

OS X includes a rich collection of developer tools, but you have to download them yourself. You can get them by searching the App Store for `XCode` or from [https://developer.apple.com/downloads](https://developer.apple.com/downloads) (for the latter, you will have to register as an Apple Developer).

**Note that XCode is a pretty large download** (on the order of a couple of gigabytes). You may want to start it downloading before you go to bed, and finish everything the next day.

Once you've downloaded and installed XCode, open up the Terminal and type

`git version`

and hit the enter/return key. You should see output like `git version 2.5.4 (Apple Git-61)`

#### ii. REQUIRED: Install XCode’s command-line tools

Some of the other technology we’ll use requires XCode’s command-line tools. To install them, you’ll need to pull up the Terminal app on your Mac. The easiest way to do this is through Spotlight Search: click the magnifying glass in the upper right-hand corner of your Mac, and start typing `Terminal`; click the result that appears labeled as an Application.

You’ll have a small white window that pops up, with a line that most likely has the name of your computer followed by a colon, tilde, and dollar-sign, e.g., `janes-mac:~ $`. There’ll also be a blinking cursor. 

Type `xcode-select --install` (note the space and two hyphens) and hit the Return/Enter key. You should see a new window pop up telling you that the Xcode command-line tools are being installed.

#### iii. Test XCode.

In the Terminal app, type `git version` and press return. You should see `git version 2.5.4 (Apple Git-61)` (or a similar number) output in the Terminal window.

#### iv. Install Homebrew

Finally, you’ll install [Homebrew](http://brew.sh/), which gives you access to a whole galaxy of developer tools. To install Homebrew, just copy and paste the line below into your Terminal window, and press return:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

You may be prompted to answer a few easy questions. A bunch of output will fly by. Once you’re returned to the command-line prompt, go onto the next step.

**Note: you will be asked for your password. Although the cursor will not move (there may not even be a cursor), the command-line is still receiving your input as you type. When you finish entering your password, press the Return/Enter key.**

#### v. Install Node.js

To install Node.js, once Homebrew has finished installing itself, just type `brew install node` and press return. A bunch of output will fly by.

### 3a. Test Node.js

If you don’t already have a Terminal window open, you’ll need to pull up the Terminal app on your Mac. The easiest way to do this is through Spotlight Search: click the magnifying glass in the upper right-hand corner of your Mac, and start typing `Terminal`; click the result that appears labeled as an Application.

At the prompt in the Terminal window (the prompt will look something like `janes-mac:~ $`), type `node -v` and hit the Return/Enter key. You’ll see another line of output similar to `v5.4.0`. (Depending on how soon you install Node.js, that version number may be slightly different, and that’s OK).

Finally, you’ll use Node’s package manager, `npm`, to install a really handy piece of software that we’ll use in class. Again at the prompt in the Terminal window, type:

    npm install http-server -g

and then press return (note the hyphen g, `-g` at the very end of the line). Unlike the single-line output you saw above, Node will output many lines, concluding with lines that look something like:

    /usr/local/bin/http-server -> /usr/local/lib/node_modules/http-server/bin/http-server
    /usr/local/bin/hs -> /usr/local/lib/node_modules/http-server/bin/http-server
    /usr/local/lib
    └─┬ http-server@0.8.5 
      ├── colors@1.0.3 
      ├── corser@2.0.0 
      ├─┬ ecstatic@0.7.6 
      │ ├── he@0.5.0 
      │ ├── mime@1.3.4 
      │ ├── minimist@1.2.0 
      │ └── url-join@0.0.1 
      ├─┬ http-proxy@1.12.0 
      │ ├── eventemitter3@1.1.1 
      │ └── requires-port@0.0.1 
      ├── opener@1.4.1 
      ├─┬ optimist@0.6.1 
      │ ├── minimist@0.0.10 
      │ └── wordwrap@0.0.3 
      ├─┬ portfinder@0.4.0 
      │ ├── async@0.9.0 
      │ └─┬ mkdirp@0.5.1 
      │   └── minimist@0.0.8 
      └─┬ union@0.4.4 
      └── qs@2.3.3 

Congratulations! You’re all set for the course.