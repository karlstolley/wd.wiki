If you’re running Linux, I assume you know what you’re doing with whatever distro you run (but if not, email me and I will help). If you're running Ubuntu Linux or another distribution based on Debian, from the command line you'll want to run:

    $ sudo apt-get update
    $ sudo apt-get install git-core

That will update your list of software packages and install Git and its dependences. To install Node.js, you'll need to run a couple of commands:

    $ curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
    $ sudo apt-get install -y nodejs build-essential
    $ sudo ln -s /usr/bin/nodejs /usr/bin/node
    $ sudo apt-get install npm

That will install Node.js and its package manager, npm. Then you can install the ``http-server`` node package for serving up web pages on the fly:

    $ sudo npm install http-server -g

(note the space before the final ``-g``). That's it. You'll have access to ``gedit``, a decent-enough text editor already.

## For Other Distributions...

You’ll need a text editor that handles syntax highlighting for HTML, CSS, and JavaScript. Use your package manager to install (or compile yourself) Git and Node.js. See https://nodejs.org/en/download/package-manager/ for Node.js options (look for the v5 instructions). And with Node’s Package Manager (npm), do a global install of the http-server package by running `npm install http-server -g` in your terminal. Be sure to have Google Chromium or another web browser that has a JavaScript console and other dev tools.

## Other Useful Links

* [www.chromium.org](http://www.chromium.org) – Chromium (open source) download and provides link to Chrome (proprietary) download page.
* [www.geany.org](http://www.geany.org) – Geany is a text editor using the GTK2 toolkit with basic features of an integrated development environment.
* [wiki.gnome.org/Apps/Gedit](https://wiki.gnome.org/Apps/Gedit) – gedit is the GNOME text editor.