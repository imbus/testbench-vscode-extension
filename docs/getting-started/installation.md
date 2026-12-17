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

1. [Choose the extension versions](#choose-the-extension-versions) that fit the target machine.
2. On a machine with internet access, find each extension in the Extensions view of VS Code.
   Right-click it and select **Download Specific Version VSIX...**. If you are asked for a platform,
   select the one of the target machine, for example Windows x64.
3. Copy the files to the target machine.
4. In the Extensions view of the target machine, open the **...** menu and select
   **Install from VSIX...**. Install the files in the order of the table.
5. Reload VS Code and verify that all four extensions are enabled.

### Choose the extension versions

The TestBench extension does not require a minimum version of the Python, Python Debugger or
RobotCode extension. They only have to be installed and enabled. The limit is the VS Code version on
the target machine: VS Code refuses to install an extension version that is too new for it.

1. Find out the VS Code version of the target machine under **Help > About** or with
   `code --version`.
2. Select the newest RobotCode version that supports this VS Code version:

    | VS Code version | RobotCode version |
    | --------------- | ----------------- |
    | 1.131 or newer  | 2.9               |
    | 1.127 – 1.130   | 2.8               |
    | 1.108 – 1.126   | 2.7               |
    | 1.103 – 1.107   | 2.2               |
    | 1.101 – 1.102   | 2.0               |

3. Select the newest release version of the Python and Python Debugger extensions. Their 2026
   versions run on every VS Code version that the TestBench extension supports.

Avoid very old versions. If the Python extension cannot provide the Python interpreter to the
TestBench extension, test generation, result import and keyword synchronization do not work.

### Compatible version combinations

Use one of these combinations if you do not want to select the versions yourself:

| RobotCode | Python               | Python Debugger      | Minimum VS Code version | Status         |
| --------- | -------------------- | -------------------- | ----------------------- | -------------- |
| 2.9.0     | 2026.14.0            | 2026.6.0             | 1.131                   | In use         |
| 2.8.0     | 2026.10.0            | 2026.6.0             | 1.127                   | Startup tested |
| 2.7.0     | 2026.8.0             | 2026.6.0             | 1.108                   | Startup tested |
| 2.6.2     | 2026.6.0             | 2026.6.0             | 1.108                   | Startup tested |
| 2.5.1     | 2026.4.0             | 2026.4.0             | 1.108                   | Startup tested |
| 2.2.0     | 2026.14.0            | 2026.6.0             | 1.103                   | Startup tested |
| 2.2       | 2026.7 (pre-release) | 2026.7 (pre-release) | 1.103                   | In use         |
| 2.0.4     | 2026.14.0            | 2026.6.0             | 1.101                   | Startup tested |

- **In use**: The combination is used in daily work with the TestBench extension.
- **Startup tested**: With TestBench extension 0.6.5 on VS Code 1.151, all extensions start, the Python
  interpreter is found and RobotCode reads Robot Framework files. Work with a TestBench server was
  not tested.

With a startup-tested combination or versions that are not listed, check after the installation that
you can generate tests, run them and import the results.

## Next steps

After installation, continue with [Quickstart](quickstart.md) to open the TestBench view, create or select a connection, and run your first workflow.
