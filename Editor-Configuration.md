This page explains how to configure several popular editors for an awesome LaTeX experience that will also help you write and format coauthor-friendly LateX code.

# VSCode

On macOS, use `brew install —cask code`.
On other platforms, install VSCode from https://code.visualstudio.com.

The best LaTeX editing experience with VSCode is via the [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) extension.

## Configuring LaTeXIndent

Navigate to the LaTeX Workshop settings, type “latexindent” in the search bar, and ensure the parameters are exactly as follow:

![IMG_0071](https://github.com/dpo/latex-styles/assets/38760/4bb68bc8-7c41-414c-b6f2-87d46573195c)

(If you are not on macOS, adjust the *path* to point to the most recent version of `latexindent`.)

Format your document by opening the palette (⌘-P) and type “format”, or use the shortcut (⌥-F).
Alternatively, it is convenient to have the document formatted every time you save.
In the LaTeX Workshop settings, search for “format on save” and activate the setting:

![IMG_0072](https://github.com/dpo/latex-styles/assets/38760/1cd66d10-b7ef-4f7d-a71e-9ddfeff0e1ca)

## Configuring ChkTeX

In the LaTeX Workshop settings, search for “chktex”.
Activate the setting to lint with chktex and adjust the path to `chktex` if necessary:

<img width="986" alt="image" src="https://github.com/dpo/latex-styles/assets/38760/57589124-a9b6-4be0-ade3-1807c1b51b81">

## Configuring LTeX

`ltex` should be enabled by default in LaTeX Workshop.
However, make sure to adjust the following options:

* Check “enable picky rules”.
* Set your native language in “Ltex > Additional Rules: Mother Tongue”.
* Set “Ltex: Check Frequency” to “save”.
* Check “Ltex: Completion Enabled”.

## Where are the Diagnostics?

In VSCode, the `chktex`, `ltex` and `textidote` diagnostics are in the “Problems” tab of the bottom panel.
Toggle the bottom panel by clicking on the button that looks like “ⓧ 2 ⚠ 3” in the bottom bar.

# Lunarvim

Install Lunarvim as instructed at https://www.lunarvim.org.