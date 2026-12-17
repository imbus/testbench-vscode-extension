---
sidebar_position: 1
title: Introduction
---

TestBench Extension for Visual Studio Code connects TestBench and Robot Framework directly inside VS Code.

## What you can do

With the extension, you can browse TestBench projects, test object versions (TOVs), test cycles, subdivisions, and keywords, generate Robot Framework test suites from TestBench structures, synchronize keywords bidirectionally between VS Code and TestBench, and import Robot Framework execution results back into TestBench.

## Core requirements

- Visual Studio Code 1.101.0 or newer
- Python 3.11 or newer
- TestBench 4.1 – 5.0
- Open VS Code workspace folder (required for write operations)

A TestBench server newer than 5.0 shows a warning after login, but you can keep working. See
[TestBench server version check](troubleshooting/troubleshooting.md#testbench-server-version-check).

The extension auto-installs these dependencies:

- Python extension (`ms-python.python`)
- RobotCode extension (`d-biehl.robotcode`)

For machines without marketplace access and for choosing the extension versions, see
[Install without internet access](getting-started/installation.md#install-without-internet-access).

## Repository

See the source code of the extension in the
[TestBench VS Code extension GitHub repository](https://github.com/imbus/testbench-vscode-extension).

## Contents

- [Installation](getting-started/installation)
- [Quickstart](getting-started/quickstart)
- [Main Views](views/main-views)
- [Projects View](views/projects-view)
- [Test Themes View](views/test-themes-view)
- [Test Elements View](views/test-elements-view)
- [Settings Reference](configuration/settings-reference)
- [Troubleshooting](troubleshooting/)
