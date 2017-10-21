Welcome to the latexdaemon wiki!

LaTeXDaemon simplifies and accelerate your LaTeX processing workflow. It runs silently in the background and automatically recompiles your document whenever it is changed, so you can concentrate on editing your document and avoid back and forth trips between your editor and the LaTeX command prompt. Secondly it significantly accelerates the overall compilation time of your document by pre-compiling the preamble: the section of your LaTeX source that loads external packages with \usepackage{...}.
The tool works by silently monitoring your documents using efficient OS-based file system notifications. All your document files are monitored including dependencies such as auxiliary .tex files or .gif/.pdf graphics. The tool uses very little OS resources and only triggers a LaTeX recompilation when necessary. In particular preamble compilation only occurs if the preamble part of the .tex document is altered.


## Preamble
In a LaTeX document, the "preamble" refers to the section of code preceding the `\begin{document}`. For a TeX document, it refers to the section of code declaring all the `\def` macros and commands used in the rest of the document.
LateXDaemon supports two kinds of preambles: external and internal.
1. In external mode, you need to define all your Latex preamble commands in a separate file named with the extension `.pre`. 
If such file is present, LaTeXDaemon will treat it as the preamble and precompile it for you. When you make further changes to your document, LaTeXDaemon then only needs to recompile the main content of the document (for LaTeX document this is all the content within `\begin{document}` and `\end{document}`) to produce the final output. If the preamble file changes, then a full recompilation will occur.
Optionally, you can include this preamble in your main .tex document so that you can still compile it with the standard tex tool chain as well as with latexdaemon.

2. In internal mode, the preamble is automatically extracted from the main .tex file and there is no need to create a separate preamble file. This is the recommended usage as it's totally transparent and does not require any modification of your document. This mode, however, only works with LaTex (not with TeX) since it requires the present of `\begin{document}` marker to automatically detect the preamble

## Auxiliary files
By default, LaTeXDaemon stores auxiliary files in a `TexAux` folder, this can be overridden with the `-aux-directory` command-line argument.

## Running post-processing commands

You can use the `-afterjob` switch to specific a command to run when the latex compilation succeeds.
So far the supported commands are:
- `dvips` run dvips on the output dvi file
- `dvipng` run dvipng on the output dvi file
- `dvips2pdf` run dvips followed by ps2pdf
- `custom` run a custom command line specified with the '-custom' option
- `rest` (default) do nothing."

