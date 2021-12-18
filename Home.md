# PDF Zoom Wizard Wiki

## Getting Started

Each release provides four downloadable assets:

* `pdfzoomwizard-linux-${VERSION}.tar.gz`
* `pdfzoomwizard-macos-${VERSION}.tar.gz`
* `pdfzoomwizard-windows-${VERSION}.zip`
* `pdfzoomwizard-${VERSION}.jar`

For Linux, Mac, and Windows, you can simply (unzip and) use the corresponding native executable. (Mac users may have to [control-click](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac) the unzipped executable first.)

If – for any reason – you want to use the provided (fat) JAR instead, you must use Java 11+.

In case you are having any trouble, feel free to open an [issue](https://github.com/beatngu13/pdf-zoom-wizard/issues/).

## The GUI

<img src="https://i.imgur.com/rM6HjYi.png" alt="PDF Zoom Wizard GUI" width="600"/>

### Mode

In "Single file" mode, only the bookmarks of a single PDF file will be modified.

In "Multiple files" mode, you would select a directory. Within this directory (and recursively all subdirectories), all bookmarks of all PDF files will be modified.

### File/directory

The file/directory to be modified, which can be selected via the "Browse" button.

### Filename infix

If the "Copy" check box is selected, PDF files won't be overwritten but copied. In this case, you have to provide an "infix" that is placed between the filename ("prefix") and the filename extension ("suffix").

Suppose you have a PDF file `my-document.pdf`, then `my-document` denotes the prefix and `.pdf` is the suffix. If you choose "-modified" as the infix, the filename will be `my-document-modified.pdf` after the bookmarks have been modified.

### Zoom level

The zoom level that will be applied to each bookmark. The PDF Zoom Wizard currently supports:

* Fit page
* Actual size
* Fit width
* Fit visible
* Inherit zoom

### Info

Displays general information and basic warning/error messages.

For a more detailed report, go to `${HOME}/.pdfzoomwizard/log.txt`. Suppose your username is "alice", then this path would be:

| OS      | Path                                    |
|---------|-----------------------------------------|
| Linux   | `/home/alice/.pdfzoomwizard/log.txt`    |
| Mac     | `/Users/alice/.pdfzoomwizard/log.txt`   |
| Windows | `C:\Users\alice\.pdfzoomwizard\log.txt` |