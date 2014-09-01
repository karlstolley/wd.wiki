#Running git commands within TextWrangler

From within TextWrangler, you can run scripts in the directory "`~/Library/Application Support/TextWrangler/Scripts`".

To run the scripts, first open the Scripts window through the TextWrangler menu.

* Window -> Pallets -> Scripts

In the Scripts window, select the script from the list, then click on the "Run" button.

When running a script, TextWrangler passes information about the frontmost open document to the script's environment.  (See the TextWrangler User Manual for more information.)

## Example scripts

### Scripted git add

    #!/bin/bash
    #
    #  When run from TextWrangler, this will execute "git add" on is the 
    #  frontmost document open in TextWrangler.
    #
    
    cd "${BB_DOC_PATH%/*}"
    git add "$BB_DOC_NAME" &> /dev/null 

### Scripted git commit

    #!/bin/bash
    #
    #  When run from TextWrangler, this will execute a
    #  "git commit" in the path of the frontmost document 
    #  open in TextWrangler.
    #
    #  The comment for the commit is set to:
    #    "Change commited automagically from TextWrangler."
    
    cd "${BB_DOC_PATH%/*}"
    git commit -m "Changes commited automagically from TextWrangler." &> /dev/null 