# PDF Zoom Wizard Wiki

## Getting Started

Make sure you have [Java](https://java.com/en/download/) (version 8) installed on your computer. Afterwards, [download](https://github.com/beatngu13/pdf-zoom-wizard/releases/) the Wizard (`pdfzoomwizard-${version}.jar`) and launch the JAR file by simply double-clicking on it. That's it!

If you are having any trouble, feel free to open an [issue](https://github.com/beatngu13/pdf-zoom-wizard/issues/).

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