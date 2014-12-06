#Running command-line utilities from within TextWrangler

In TextWrangler, you can run scripts in the directory "`~/Library/Application Support/TextWrangler/Scripts`".

To run the scripts, first open the Scripts window through the TextWrangler menu.

* Window -> Pallets -> Scripts

In the Scripts window, select the script from the list, then click on the "Run" button.

When running a script, TextWrangler passes information about the frontmost open document to the script's environment.  (See the [TextWrangler User Manual](http://www.barebones.com/support/textwrangler/manual.html) for more information.)


## Example scripts

### Scripted git add

```bash
#!/bin/bash
#
#  When run from TextWrangler, this will execute "git add" on is the 
#  frontmost document open in TextWrangler.
#
#  MJF

  # Change to directory of frontmost file
cd "${BB_DOC_PATH%/*}"

  # Add file, redirect output to nowhere
git add "$BB_DOC_NAME" &> /dev/null 
```

### Scripted git commit

```bash
#!/bin/bash
#
#  When run from TextWrangler, this will execute a
#  "git commit" in the path of the frontmost document.
#
#  When called, it opens a temporary file in the system
#  editor for making commit comments.  The editor window
#  must be closed for the script to continue.
#
#  06-Sep-14
#  MJF

  # Change to directory of frontmost file
cd "${BB_DOC_PATH%/*}"

  # Create a temp file for comments
Mtmp=$(mktemp /tmp/git-commit.XXXX)

  # Start commit comment in temp file.
printf "From TW: " >> $Mtmp

  # Open file to add comments ; the "W"
  # option waits until the editor is
  # closed before continuing script
open -Wne $Mtmp || exit		

  # Commit, redirect output to nowhere
git commit --file=$Mtmp &> /dev/null

  # Remove temp file
rm $Mtmp
```

### Scripted processing HAML and LESS files

```bash
#!/bin/bash
#
#  Script to generate HTML or CSS from the frontmost doc
#  open TextWrangler.
#
#  Assumes that HAML or LESS file is in `~/src` while
#  `html` files are in `~/` and `css` files are in `~/css`.
#
#  Overwrites HTML and CSS without warning.  Might be a good
#  idea to do `git commit` before running
#
#  06-Dec-14
#  MJF

  #Use info passed from TextWrangler to populate some variables
Dpath="${BB_DOC_PATH%/*}"  #path
Dbase="${BB_DOC_NAME%.*}"  #filename without extension
Dext="${BB_DOC_NAME##*.}"  #extension

  # Change to directory of frontmost file
cd "$Dpath"

  #Determine what processor to use based on the file extension
case $Dext in

  haml ) haml -q "$BB_DOC_NAME" > "../$Dbase.html" ;;  #`-q` = use double quotes
  less ) lessc "$BB_DOC_NAME" > "../css/$Dbase.css" ;;

esac
```














