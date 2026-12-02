---
sidebar_position: 1
title: Troubleshooting
---

| Symptom                                                                    | Likely Cause                                                      | Resolution                                                                                                                                                |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Extension in read-only mode                                                | No folder/workspace opened                                        | Open a workspace folder in VS Code.                                                                                                                       |
| **Upload Execution Results To TestBench** button is missing in Test Themes | Test Themes opened from TOV instead of cycle                      | Open a cycle from Projects View; upload is cycle-context only.                                                                                            |
| Test generation or upload skipped some selected items                      | One or more Test Theme tree items are locked by another user      | Locked items are skipped by design. Check lock status/owner in TestBench, unlock (or wait until unlocked), then run the operation again.                  |
| Uploading execution results fails                                          | `output.xml` missing or wrong path                                | Verify **outputXmlFilePath** and test runner output location.                                                                                             |
| No CodeLens actions available for a resource file                          | Invalid or missing resource metadata/context                      | Ensure the correct TOV context is selected in Projects View and verify that `tb:uid` and `tb:context` exist and match the selected context.               |
| TLS/certificate errors                                                     | Untrusted server certificate                                      | Configure **certificatePath** or **NODE_EXTRA_CA_CERTS**.                                                                                                 |
| Unexpected redirect to login view                                          | Session could not be recovered automatically                      | Check network/server availability, then sign in again. If this persists, verify proxy/certificate settings and server reachability.                       |
| Login is refused with **Incompatible TestBench server version**            | TestBench server is older than the version the extension supports | Install the extension version named in the dialog, or update the TestBench server. See [TestBench server version check](#testbench-server-version-check). |
| Warning that the TestBench server is newer than the supported version      | Extension is older than the connected TestBench server            | You can keep working. Check for an extension update from the warning. See [TestBench server version check](#testbench-server-version-check).              |

## Session keep-alive and automatic recovery

- While you are logged in, the extension sends a keep-alive request (`GET /2/login/session`) every 30 seconds to prevent session timeout.
- Temporary request failures are retried automatically (typically up to 3 retries with a short delay between attempts).
- If keep-alive returns HTTP `401` (Unauthorized), the extension first attempts silent re-authentication.
- If retries and re-authentication do not recover the session, or if API requests continue to fail with session-expired/forbidden or network-unreachable conditions, the extension performs a local logout and returns to the login view.

## TestBench server version check

On every login the extension reads the version of the TestBench server and compares its major and
minor version with the range of TestBench versions the installed extension supports (currently
`4.1` – `4.2`). The patch version is ignored, so extension support for TestBench `4.1` also covers
server version `4.1.03`.

The check exists because the extension updates itself automatically while a TestBench installation
does not. Without it, an auto-updated extension could silently talk to a server it does not support.

There are four outcomes:

| Server version                        | Behavior                                                                |
| ------------------------------------- | ----------------------------------------------------------------------- |
| Within the supported version range    | Login continues, nothing is shown.                                      |
| **Older** than the supported versions | Login is refused with a dialog; this combination is known not to work.  |
| **Newer** than the supported versions | Login continues; a warning is shown once.                               |
| Cannot be determined or read          | Login is refused; check the connection details and server reachability. |

### Older than the supported version

This combination is known not to work, so the extension refuses the connection and returns to the
login view. The dialog names the TestBench versions the extension supports and, where one exists, the
last extension version that supported your server version. Either install that extension version or
update the TestBench server.

### Newer than the supported version

After login, a warning like this can appear in the lower right corner of VS Code:

> Connected TestBench server 4.3.01 is newer than TestBench 4.2, the newest version supported by
> TestBench extension 1.4.0. You can keep working; if something behaves unexpectedly, an extension
> update may be required.

The version numbers in the message are examples. The warning shows the version of your TestBench
server, the newest TestBench version the extension supports, and the installed extension version.

#### What the warning means

Your TestBench server is newer than the extension. When this extension version was released, your
TestBench version did not exist yet, so the extension has not been tested with it.

The warning is not an error and does not mean that something is broken:

- You are signed in and can work as usual.
- The warning does not change any data, either in TestBench or in your workspace.
- Most TestBench updates do not change the interface the extension uses. In many cases everything
  keeps working.

There is one risk. A newer TestBench version may have changed parts of its interface. If it has,
single functions of the extension can fail or behave differently, for example test generation,
keyword synchronization or uploading execution results. The warning tells you where to look first if
this happens.

The warning appears once per TestBench server version and VS Code window. It does not appear again
on every action. After a VS Code restart or in a new window, it appears again on the next login.

#### What to do

1. Keep working.
2. To look for a newer extension version, select **Check for Extension Updates** in the warning.
   VS Code then checks for extension updates and opens the page of the TestBench extension. If an
   update is offered there, install it.
3. If no update is available yet, an extension version for your TestBench version has not been
   published yet. This is normal shortly after a TestBench release. Keep working with the installed
   version.
4. If a function of the extension fails, check for an extension update first. If no update is
   available, report the problem together with the TestBench version and the extension version
   shown in the warning.

To get a supporting extension version as soon as it is published, keep **Extensions: Auto Update**
switched on in the VS Code settings. If auto update is switched off, check for updates yourself
after every TestBench update.

:::note
The extension does not ask the Marketplace for updates itself. **Check for Extension Updates** uses
the update check that is built into VS Code.
:::

## Reset and recovery actions

### Reload Window

Use **Reload Window** when the extension UI appears out of sync, for example after connection changes, missing/disabled view actions, or stale tree content.

To run it:

1. Open the Command Palette (**Ctrl+Shift+P** / **Cmd+Shift+P**).
2. Run **Developer: Reload Window**.

### TestBench: Clear All Extension Data

Use **TestBench: Clear All Extension Data** when problems persist after a reload and you want to reset extension state.

You can trigger it from the Command Palette:

1. Open the Command Palette (**Ctrl+Shift+P** / **Cmd+Shift+P**).
2. Run **TestBench: Clear All Extension Data**.

:::warning
**Clear All Extension Data** removes persisted extension data, including stored connections. This operation cannot be undone.
:::

![Clear All Extension Data command](./images/ClearAllExtensionDataCommand.png)

## Need more help?

For bug reports or feature requests, use the
[TestBench VS Code extension GitHub repository](https://github.com/imbus/testbench-vscode-extension).
