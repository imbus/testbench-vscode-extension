---
sidebar_position: 1
title: Installation
---

## Requirements

- Visual Studio Code 1.101.0 or newer
- Python 3.11 or newer
- TestBench 4.1 – 5.0
- Open VS Code workspace folder (required for write operations)

The extension checks the TestBench server version on every login. A server older than TestBench 4.1
is refused. A server newer than TestBench 5.0 only shows a warning, and you can keep working. See
[TestBench server version check](../troubleshooting/troubleshooting.md#testbench-server-version-check).

## Install the extension

1. Install the [TestBench extension from the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=imbus.testbench-extension). You can also find it in the Extensions view by searching for the extension identifier `imbus.testbench-extension`.
2. Verify that the extension is enabled in VS Code.
3. If prompted, reload VS Code to complete activation.

![TestBench extension login page in VS Code](./images/ExtensionLoginPage.png)

## Automatically installed dependencies

The extension installs these VS Code dependencies automatically:

- Python extension (`ms-python.python`)
- RobotCode extension (`d-biehl.robotcode`)

RobotCode in turn requires the Python Debugger extension (`ms-python.debugpy`).

Automatic installation needs access to an extension marketplace. Without it, follow
[Install without internet access](#install-without-internet-access).

## Install without internet access

On a machine that cannot reach a marketplace, install every extension from a VSIX file. VS Code
cannot download missing dependencies there, so you need all four files:

| Extension       | Identifier                  | VSIX file             |
| --------------- | --------------------------- | --------------------- |
| Python          | `ms-python.python`          | Separate per platform |
| Python Debugger | `ms-python.debugpy`         | Separate per platform |
| RobotCode       | `d-biehl.robotcode`         | Same for all          |
| TestBench       | `imbus.testbench-extension` | Same for all          |

1. On a machine with internet access, find each extension in the Extensions view of VS Code.
   Right-click it and select **Download Specific Version VSIX...**. If you are asked for a platform,
   select the one of the target machine, for example Windows x64.
2. Copy the files to the target machine.
3. In the Extensions view of the target machine, open the **...** menu and select
   **Install from VSIX...**. Install the files in the order of the table.
4. Reload VS Code and verify that all four extensions are enabled.

### Compatible extension versions

The TestBench extension does not enforce specific versions of its dependencies. These combinations
are known to work:

| RobotCode | Python    | Python Debugger |
| --------- | --------- | --------------- |
| 2.9       | 2026.14   | 2026.6          |
| 2.2       | 2026.7 \* | 2026.7 \*       |

\* Only published as a pre-release version.

Versions between these combinations (RobotCode 2.2 – 2.9, Python 2026.7 – 2026.14, Python Debugger
2026.6 – 2026.7) are expected to work but have not been tested individually. If you are free to
choose, use one of the combinations listed above.

RobotCode also determines the minimum VS Code version. VS Code refuses to install a RobotCode version
that is too new for it:

| RobotCode | Minimum VS Code version |
| --------- | ----------------------- |
| 2.9       | 1.131.0                 |
| 2.8       | 1.127.0                 |
| 2.3 – 2.7 | 1.108.0                 |
| 2.2       | 1.103.0                 |

## Next steps

After installation, continue with [Quickstart](quickstart.md) to open the TestBench view, create or select a connection, and run your first workflow.
