1. **What are Progressive Web Apps?**

   > Progressive Web Apps are web apps that use emerging web browser APIs and features along with traditional progressive enhancement strategy to bring a native app-like user experience to cross-platform web applications. Progressive Web Apps are a useful design pattern, though they aren't a formalized standard. PWA can be thought of as similar to AJAX or other similar patterns that encompass a set of application attributes, including use of specific web technologies and techniques. This set of docs tells you all you need to know about them.

   (From [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps))

2. **How to install and use this project?**

   Check other pages in this wiki for detailed user instructions. Check the repository itself and the source code for more technical documentation.

3. **How to install this project to a different location (for example, `/usr/local`)?**

   Follow the instructions from [this issue](https://github.com/filips123/FirefoxPWA/issues/17#issuecomment-874002171).

3. **How to install the browser runtime to a different location (for example, `~/.local/share`)?**

   Follow the instructions from [this issue](https://github.com/filips123/FirefoxPWA/issues/24#issuecomment-875552718).

4. **How to use this project with an alternative Firefox version (for example, LibreWolf)?**

   Steps for LibreWolf, similar for other Firefox versions:
   1. Download portable LibreWolf for your system. For Windows, portable ZIP version, and for Linux, portable `.tar.bz2`.
   2. Replace existing Firefox installation made by FirefoxPWA with LibreWolf.
   3. Symlink `firefox.exe`/`firefox` with `librewolf.exe`/`librewolf-bin`.

   Firefox installation locations:
   - Windows: `%APPDATA%\FirefoxPWA\runtime\`
   - Linux: `$XDG_DATA_HOME/firefoxpwa/runtime/` or `$HOME/.local/share/firefoxpwa/runtime/`
   - macOS: `$HOME/Library/Application Support/firefoxpwa/runtime/`

5. **How to install addons inside PWA profile?**

   You can open the built-in addon manager using a standard keyboard shortcut or app menu, or pressing `F6` and entering `addons.mozilla.org`.

6. **Why can't I install the website I want?**

   If you are building a development extension build yourself, the auto-reloading feature may prevent the extension from running on certain websites. To be able to install such websites, you either need to build a production build or use a pre-built extension.

   [Some Mozilla websites](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Content_scripts) block extension content scripts for security reasons. You cannot install that sites, and this cannot be fixed. You may be able to install them manually using the command-line program.

   If the website is not a valid PWA, the page (address bar) action will not appear. However, you can install such websites from the main extension/browser action (the same place where all installed PWAs are listed). This way of installing sites does not require PWA manifest, so it should work with basically any website.

   If there is a problem while installing the website, try refreshing and installing it again. If it still doesn't work, check [[the troubleshooting steps|Troubleshooting]] and report an issue. You can also try installing it using [the command-line program](https://github.com/filips123/FirefoxPWA/tree/main/native#site-management).