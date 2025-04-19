## General guidelines

Your LaTeX source will be managed by Git.
Please write **exactly one sentence per line**, as that will make it much easier to visualize diffs when you make changes.

Your co-authors will have to read it.
Therefore, it should be treated exactly as you treat code.
That means:
1. use comments where appropriate;
2. indent text and LaTeX commands inside environments;
3. indentation should be 2 spaces (no TABs);
4. use spaces between commands, arithmetic operators, math operators, etc.

## References in the text

We use Natbib, which means that we do not use the `\cite{}` command.
Instead, we only use Natbib commands, such as `\citep{}` and `\citet{}`.

The `\citep{}` command will produce a reference of the form `[1]` whereas `\citet{}` will produce `Wright and Orban [1]`.
The advantage of `\citet{}` is that it displays author names so that they can be worked into a sentence.
For example, `Wright and Orban [1] study an interior-point method ...`.

Some of the main Natbib commands are
```
% \citet{jon90}                   -->     Jones et al. (1990)
% \citet[chap. 2]{jon90}          -->     Jones et al. (1990, chap. 2)
% \citep{jon90}                   -->     [1]
% \citep[chap. 2]{jon90}          -->     [1, chap. 2]
% \citet*{jon90}                  -->     Jones, Baker, and Williams (1990)
```

Please refer to the Natbib cheat sheet at https://gking.harvard.edu/files/natnotes2.pdf.
A guide is available at https://bibtex.eu/natbib.

## Bibliography file

Every entry must have a `doi` field.
If (and only if) a DOI is not available, a `url` field is an acceptable replacement.

Article entries: the `journal` field should use the abbreviations found in `abbrv.bib`.
If a journal is not present in `abbrv.bib`, please submit a pull request [here](https://github.com/dpo/latex-styles/pulls).
Journal abbreviations may be found, e.g., [here](https://images.webofknowledge.com/WOKRS51B6/help/WOS/A_abrvjt.html), [here](https://library.caltech.edu/c.php?g=512744&p=4327657) or [here](https://legacyfileshare.elsevier.com/promis_misc/BMCL_Abbreviations.pdf), among others.
([Google "journal abbreviations"](https://www.google.ca/search?q=journal+abbreviations&sca_esv=cc5939a42d82a808&source=hp&ei=01cAaPXREa6Hw8cPkqPdqQs&iflsig=ACkRmUkAAAAAaABl4wCJbG00SGzZG97O6Z5pdJgPmBRt&ved=0ahUKEwi1h-_g892MAxWuw_ACHZJRN7UQ4dUDCBA&uact=5&oq=journal+abbreviations&gs_lp=Egdnd3Mtd2l6IhVqb3VybmFsIGFiYnJldmlhdGlvbnMyBRAAGIAEMgUQABiABDIFEAAYgAQyBRAAGIAEMgUQABiABDIFEAAYgAQyBRAAGIAEMgUQABiABDIFEAAYgAQyBRAAGIAESKsdUABY_BtwAHgAkAEAmAFioAG5C6oBAjIxuAEDyAEA-AEBmAIVoAL7C8ICDhAAGIAEGLEDGIMBGIoFwgILEC4YgAQY0QMYxwHCAgsQABiABBixAxiDAcICDhAuGIAEGLEDGIMBGIoFwgIIEC4YgAQYsQPCAgsQLhiABBixAxiDAcICFhAuGIAEGLEDGNEDGIMBGMcBGIoFGArCAggQABiABBixA8ICDhAuGIAEGLEDGNEDGMcBwgILEC4YgAQYsQMY1ALCAgsQLhiABBjHARivAcICBRAuGIAEmAMAkgcEMTkuMqAH6aMBsgcEMTkuMrgH-ws&sclient=gws-wiz); do not make up an abbreviation.)

## Labels

Only add a label to an equation, a section, or any other item that will be referenced in the text.
If an equation is not referenced, it should not be numbered.

Be mindful of spaces and readability when adding labels.
Do not use
```latex
\begin{equation}
  \label{eq:kkt}
  \nabla f(x) = 0
\end{equation}
```
because the space before `\label` could lead to an erroneous page reference.
Note that the newline after `\begin{equation}` is itself a space.
We could write `\begin{equation}\label{eq:kkt}` but that is difficult to read.
Use this instead:
```latex
\begin{equation}%  <-- note the comment sign
  \label{eq:kkt}
  \nabla f(x) = 0
\end{equation}
```

## References to labels

Refer to equations with `\eqref{}`.
A non-breakable space should always appear before this command:
```latex
We state the KKT conditions in~\eqref{eq:kkt}.
```

Avoid forward reference.
A label should always appear before you refer to it.

Refer to everything else with `\Cref{}`, including sections, algorithms, items, assumptions, theorems, etc.
A non-breakable space is not necessary before this command.

Do not use `\Cref{}` to refer to equations.

## A Note on Writing in English

English is not our first language.
It is normal that we are not experts at writing it.
Here are a few simple recommendations that will make your life easier and improve your paper:

* make short sentences that are to the point;
* short is better than long if no information has been lost (use fewer words when possible);
* use the present tense whenever possible;
* use an active rather than passive voice ("We state the KKT conditions as..." instead of "The KKT conditions are stated as...");
* every word should be strictly necessary and carry information.

An example of a sentence containing words that do not carry informations is:

`If Assumption X is satisfied, then we have \(f(x) = 0\).`
Write instead `Under Assumption X, \(f(x) = 0\).`
