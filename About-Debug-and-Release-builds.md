Each build of the Wired software suite on macOS is distributed in two separated versions, **Debug** and **Release**.

The **Release** is the application version you use daily and which relies on many precious resources (settings, chat and message history, etc) located into your user library (`~/Library`). In order to not disturb your day to day usage of the applications, and to not mess up with these resources, users volunteer to test new update are required to use the **Debug** version.

Both versions use different resources files, respectively located:

**Preferences:**

* `~/Library/Preferences/fr.read-write.WiredClient.plist`
* `~/Library/Preferences/fr.read-write.WiredClientDebug.plist`