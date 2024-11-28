# Welcome to the dummyRepoToEvaluateGitPages wiki!

This page is written in Markdown.

[Page AnotherPage as absolute link.](https://github.com/PeterVranken/dummyRepoToEvaluateGitPages/wiki/AnotherPage)

[Page AnotherPage as relative link.](AnotherPage)

[Page AnotherPage as relative link with ./.](./AnotherPage)

[GitPages as absolute link.](https://petervranken.github.io/dummyRepoToEvaluateGitPages/)

[Git Code as absolute link.](https://github.com/PeterVranken/dummyRepoToEvaluateGitPages)

# The differences between Git Pages and Wiki

Wiki supports no HMTL. All page content is defined by markdown source code, mostly Asciidoc or Markdown. The folder tree of the repository is scanned and each found file of this format is treated an independent Wiki page. All Wiki pages are listed in the side bar and each side bar element is displayed as TOC of the page (i.e., we get a view of nested section headers).

Some content, which is addressed to by link from a Wiki page can't be managed inside the Wiki repository. If it were expressed by some markdown, then it became an own top-level page. If it is uploaded as HTML to the Wiki repository, then it can't be shown in nicely rendered way; using the link to such a file will just print the HTML source code.

Git Pages doesn't offer on-the-fly translation of markdown source code. It operates on HTML files, wherever they may origin from. Practically, it means that the source files are translated on the local machine and the gained HTML file is uploaded. This leads to another look and feel as for the Wiki pages.

HTML formatted content in the Git Pages can of course be addressed by absolute URL from a Wiki page. This way, a Wiki page can have some accessible content, which is not an own top-level page, but the comfort of automatic markdown translation has gone and the differing look-and-feel is also not so nice. Moreover, the content management is more difficult, as content is spread over two repositories and it is no longer movable as absolute links are required to cross the border between the two repos.

## Subsection

How to have URLs to a sub-section of a page? Let's try:

[Subsection on this page: ](#The%20differences%20between%20Git%20Pages%20and%20Wiki)

[Subsection on this page, absolute: ](https://github.com/PeterVranken/dummyRepoToEvaluateGitPages/wiki/Home/#The%20differences%20between%20Git%20Pages%20and%20Wiki)



