---
title: "This a the page title set by YAML metadata"
author: P. Vranken-Ehlers
fontsize: 12pt
---

# Sub-Sub Page

This page is written in Markdown. It is a file somewhere in a nested folder, but GitHub treats it as a normal root-level page. It is not a (private) sub-element of some other page.

Evidently, any Markdown or Asciidoc file found anywhere in the repository seems to constitute its own Wiki page. If the page's source file requires decomposition into different files then we likely need to use include directives.

Content, which should be addressable by link from a page, but which is not itself a root-level page, seems to be not supported. We can of course put such content into the git pages of the same repository but this has the disadvantage that only HTML is supported for Git pages. The translation of the source file needs to be done on the local host, the generated HTML is uploaded, but the look and feel is quite different to what Git does for Wiki pages.

## Subsection

How to have URLs to a sub-section of a page? Let's try:

[Subsection on this page: ](#Subsection)

[Subsection on this page, absolute: ](https://github.com/PeterVranken/dummyRepoToEvaluateGitPages/wiki/readMe#Subsection)

[Title section on this page, absolute: ](https://github.com/PeterVranken/dummyRepoToEvaluateGitPages/wiki/readMe#Sub-Sub-Page)

[Subsection on other page: ](Home#The-differences-between-Git-Pages-and-Wiki)

[Subsection on other page, absolute: ](https://github.com/PeterVranken/dummyRepoToEvaluateGitPages/wiki/Home#The-differences-between-Git-Pages-and-Wiki)
