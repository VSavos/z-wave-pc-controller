# Z-Wave PC Controller

## Description

The Z-Wave PC Controller is a GUI tool used to setup a Z-Wave network and operate nodes.
It needs a Z-Wave Serial API controller (connected via USB or IP).

Application is made to control actual devices, or simulated
applications (z-wave-stack-binaries, GNU/Linux port of z-wave-stack).

Full documentation is maintained on project's wiki at:

- https://github.com/Z-Wave-Alliance/z-wave-pc-controller/wiki

Watch it in action with this
[Z-Wave Summit 2024's demo](https://youtu.be/Ne9Q4NJ-Cuo?t=207#z-wave-stack-silabs-pal-20240502).


## Usage

The .NET 10 WPF application runs on Windows.

## Build prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) (for running the application)
- [z-wave-pc-controller](https://github.com/Z-Wave-Alliance/z-wave-pc-controller) with its submodules:
  - [z-wave-tools-core](https://github.com/Z-Wave-Alliance/z-wave-tools-core):
    - [z-wave-blobs](https://github.com/Z-Wave-Alliance/z-wave-blobs)

Submodules are using relative paths to ensure accessibility to GitHub actions. It means, when forked, the submodules need to be forked as well.

The PC tools can be built on the command line using [Build Tools for Visual Studio](https://visualstudio.microsoft.com/downloads/).

## Build

Run this once:
```
MSBuild.exe z-wave-pc-controller\ZWaveController.sln -restore -verbosity:minimal
```

Build for debug:
```
MSBuild.exe z-wave-pc-controller\ZWaveController.sln -property:Platform="Any CPU" -property:Configuration=Debug -p:OutputPath=artifacts\debug -verbosity:minimal
```

Build for release:
```
MSBuild.exe z-wave-pc-controller\ZWaveController.sln -property:Platform="Any CPU" -property:Configuration=Release -p:OutputPath=artifacts\release -p:DebugType=None -p:DebugSymbols=false -verbosity:minimal
```

## References

- https://github.com/Z-Wave-Alliance/z-wave-pc-controller
- https://docs.silabs.com/z-wave/1.0.1/z-wave-docs/zwave-tools
- https://www.silabs.com/developer-tools/simplicity-studio
- https://community.silabs.com/s/article/How-to-get-Z-Wave-PC-Controller-and-Zniffer-tools


## Legal info

SPDX-License-Identifier: BSD-3-Clause
SPDX-FileCopyrightText: Silicon Laboratories Inc. <https://www.silabs.com>
SPDX-FileCopyrightText: Z-Wave Alliance <https://z-wavealliance.org>
