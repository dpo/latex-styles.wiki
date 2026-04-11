The following instructions were provided by @farhadrclass.

# Download or Clone the Repository

First, download or clone the `dpo/latex-styles` repository to a permanent folder on your PC.
We recommend cloning as it will be easy to pull new updates later.

Example path: `C:\Users\YourName\Documents\latex-styles`.

# Choose Your Setup Method

You have two options: configure this globally for your entire PC, or configure it locally just inside VSCode.

## Method A: Global Windows Environment Variables

This method ensures the styles work in VSCode, the command line, and any other LaTeX editor you might use.

1. Press the Windows Key, type *Environment Variables*, and select *Edit the system environment variables*
2. click the *Environment Variables...* button at the bottom right
3. under *User variables* (the top section), click *New...* and create the following variables:

- Variable name: `LATEX_STYLES`
- Variable value: `C:\Users\YourName\Documents\latex-styles` (adjust to your actual path)

Now, create three more variables. In Windows, we use semicolons (;) instead of colons (:). 

- Variable name: `TEXINPUTS`
- Variable value: `.;%LATEX_STYLES%\styles//;`

The `//` tells LaTeX to search all subfolders. The trailing semicolon is critical&mdash;it tells the LaTeX engine to append its default system packages so you don't break standard commands.

- Variable name: `BSTINPUTS`
- Variable value: `.;%LATEX_STYLES%\styles\common;`

and, finally,

- Variable name: `BIBINPUTS`
- Variable value: `.;%LATEX_STYLES%\share;`

Restart VSCode. VSCode must be completely restarted to detect new Windows environment variables.

## Method B: VSCode `settings.json` (Local to VSCode)

If you only want to use these styles inside VSCode (via the LaTeX Workshop extension) and don't want to touch Windows system settings, you can pass the paths directly to the compiler.

Open VSCode and go to your settings (`Ctrl + ,`).
Click the *Open Settings (JSON)* icon (the small page with a curved arrow) in the top right corner.
Find your `latex-workshop.latex.tools` array.
Add an `env` block to your primary compiler (usually `latexmk` or `pdflatex`). Note the use of forward slashes (`/`) to avoid JSON escape errors:

```json
"latex-workshop.latex.tools": [
    {
        "name": "latexmk",
        "command": "latexmk",
        "args": [
            "-synctex=1",
            "-interaction=nonstopmode",
            "-file-line-error",
            "-pdf",
            "-outdir=%OUTDIR%",
            "%DOC%"
        ],
        "env": {
            "TEXINPUTS": ".;C:/Users/YourName/Documents/latex-styles/styles//;",
            "BSTINPUTS": ".;C:/Users/YourName/Documents/latex-styles/styles/common;",
            "BIBINPUTS": ".;C:/Users/YourName/Documents/latex-styles/share;"
        }
    }
]
```