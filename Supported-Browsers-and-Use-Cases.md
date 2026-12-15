# Browser compatibility overview

| |Chromium|WebKit|Firefox|
|---|---|---|---|
|Connect|yes|no|no|
|LaunchBundled|yes|yes|yes|
|LaunchInstalled|yes|no|yes*|

\* no guarantee that all features work with installed browsers; use the Playwright-bundled browser for best compatibility.

Since NatLaWebTest is based on Playwright, refer to [Playwrights documentation on supported browsers](https://playwright.dev/docs/browsers) for more details not explicitly covered here.

# Chromium

*Connect*: Connects to the provided browser instance using Chrome DevTools Protocol (CDP). Useful for interacting with embedded Browsers (see below).
*LaunchBundled*: Launches bundled Chromium browser. Requires execution of `playwright.ps1 install` in bin folder of compiled test project to download chromium into Playwrights browser cache. Otherwise, Playwright throws an error.
*LaunchInstalled*: Launches an installed Chromium based browser. Requires `browserExecutablePath` set in `rotbarsch.reqnroll.json`. 

For example, to use the bundled Chromium for testing:
```json
{
  "browserType": "Chromium",
  "browserMode": "LaunchBundled"
}
```

## Microsoft Edge, Google Chrome and other Chromium based browsers. 

Modern Microsoft Edge, Google Chrome and other browsers are also Chromium based and can be used with NatLaWebTest. 

For example, to use the installed Microsoft Edge browser for testing:
```json
{
  "browserType": "Chromium",
  "browserMode": "LaunchInstalled",
  "browserExecutablePath": "C:\\Program Files (x86)\\Microsoft\\Edge\\Application\\msedge.exe"
}
```

## WebView2 and similar embedded browsers (Electron, CEF,...)

WebView2 and other "browser inside desktop app" use-cases like Electron, CEF, etc. are generally also Chromium based. In order to do so, use the `connect` mode and start the relevant application with exposed CDP Port, for example by setting the environment variable `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` for applications using WebView2.

See the [Playwright Documentation regarding WebView2](https://playwright.dev/dotnet/docs/webview2) for more information.

For example, an embedded Chromium browser with exposed CDP Port 9222 can be controlled as follows:
```json
{
  "browserType": "Chromium",
  "browserMode": "Connect",
  "cdpEndpointUrl": "http://localhost:9222",
}
```

# WebKit

WebKit is the engine powering Apples Safari Browser. Keep in mind, Safari as it is does not support any kind of playwright support. 
WebKit only supports the `LaunchBundled` browser mode, using Playwrights patched WebKit browser. Safari is not used, even when installed.

For example, to use the bundled WebKit for testing:
```json
{
  "browserType": "WebKit",
  "browserMode": "LaunchBundled"
}
```

# Firefox

Firefox is powered by the Gecko Engine and supports both `LaunchBundled` and `LaunchInstalled` browser modes.
When using `LaunchInstalled`, also provide `browserExecutablePath` in `rotbarsch.reqnroll.json`.

For example, to use the bundled Firefox for testing:
```json
{
  "browserType": "Firefox",
  "browserMode": "LaunchBundled"
}
```