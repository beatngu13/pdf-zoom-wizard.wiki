# PDF Zoom Wizard Wiki

## Getting Started

Make sure you have [Java](https://java.com/en/download/) (version 8) installed on your computer. Afterwards, [download](https://github.com/beatngu13/pdf-zoom-wizard/releases/) the Wizard (`pdfzoomwizard-${VERSION}.jar`) and launch the JAR file by simply double-clicking on it. That's it!

If you are having any trouble, feel free to open an [issue](https://github.com/beatngu13/pdf-zoom-wizard/issues/).

## The GUI

<img src="https://i.imgur.com/rM6HjYi.png" alt="PDF Zoom Wizard GUI" width="600"/>

### Mode

In "Single file" mode, only the bookmarks of a single file are going to be modified, which can be selected via the "Browse" button.

In "Multiple files" mode, you would select a directory. Within this directory (enclosing subdirectories included), all bookmarks of all PDF files will be modified.

### File/directory

The file/directory that will be modified.

### Filename infix

If the "Copy" check box is selected, PDF files won't be overwritten but copied. In this case, you have to supply an "infix" that is placed between the filename ("prefix") and the file extension ("suffix"). Suppose you have a PDF file `my-document.pdf`, then `my-document` denotes the prefix and `.pdf` is the suffix. If you choose "-modified" as infix, the filename will be `my-document-modified.pdf` after the bookmarks have been modified.

### Zoom level

The zoom level that will be applied to each bookmark. The PDF Zoom Wizard currently supports:

* Fit page
* Actual size
* Fit width
* Fit visible
* Inherit zoom

### Info

Displays general information and basic warning/error messages. For a more detailed report, go to `${HOME}/.pdfzoomwizard/log.txt`. Suppose your username is "alice", then this path would be:

| OS      | Path                                    |
|---------|-----------------------------------------|
| Linux   | `/home/alice/.pdfzoomwizard/log.txt`    |
| Mac     | `/Users/alice/.pdfzoomwizard/log.txt`   |
| Windows | `C:\Users\alice\.pdfzoomwizard\log.txt` |

## Troubleshooting

### OpenJDK and OpenJFX

The Wizard uses JavaFX. In case your system runs with OpenJDK, you might consider having a look at [this Stack Overflow question](https://stackoverflow.com/q/18547362/).

### Java 9 or higher

The Wizard is currently limited to Java 8, which is why you may get an error like this if you try to launch it with Java 9 or higher:

```
Error: Could not find or load main class com.github.beatngu13.pdfzoomwizard.Launcher
Caused by: java.lang.NoClassDefFoundError: javafx/application/Application
```

Therefore, please use [Oracle's Java 8](https://java.com/en/download/) for now.