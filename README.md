# Java Download Manager

A command-line download manager written in Java. Give it a direct link to a file and an output folder, and it checks both, downloads the file over HTTP(S), and keeps a log of every download.

## Features

- **Checks your input:** the URL must match a URL pattern, and the output folder must exist. Clear error messages come from [`configs/constants/Exception.properties`](configs/constants/Exception.properties).
- **Downloads** with `HttpURLConnection`, streaming the file into the folder you chose.
- **History:** each download's URL and status (Success or Fail) is added to `file/file.txt`.
- **Logging** with log4j, configured in [`configs/logger/logger.properties`](configs/logger/logger.properties).
- **Custom exceptions** for a bad URL or path (`UrlException`, `PathException`).

The link should end in the file's extension (for example `.pdf` or `.zip`) so the saved file gets the right name.

## Build and run

Requires a JDK (8 or later). Run these from the project folder:

```bash
# Windows
javac -cp libs\log4j-1.2.17.jar -d classes src\com\ncu\exceptions\*.java src\com\ncu\validators\*.java src\com\ncu\processors\*.java src\com\ncu\main\*.java
java -cp classes;libs\log4j-1.2.17.jar com.ncu.main.Driver

# macOS / Linux
javac -cp libs/log4j-1.2.17.jar -d classes $(find src -name "*.java")
java -cp classes:libs/log4j-1.2.17.jar com.ncu.main.Driver
```

Then paste a download link and an output folder when asked.

> The config paths in the code use Windows-style `\` separators, because the project was built on Windows. On macOS or Linux, change them to `File.separator` for logging and history to work.

## Project structure

```
src/com/ncu/
├── main/Driver.java            Entry point: asks for input, runs the download
├── validators/Validator.java   URL pattern and output-folder checks
├── processors/Download.java    Downloads over HttpURLConnection
├── processors/CreateFile.java  Adds each download to file/file.txt
└── exceptions/                 UrlException, PathException
configs/                        Error messages and log4j settings
libs/log4j-1.2.17.jar           Logging library
```

## Notes

This was a college group project (2019). It uses **log4j 1.2.17**, which is end-of-life and has known vulnerabilities. That's fine for running it locally, but a modern version should use Log4j 2 or `java.util.logging`.

## License

[MIT](LICENSE)
