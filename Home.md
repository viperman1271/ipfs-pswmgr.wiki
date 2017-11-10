## Table of Contents

- [Getting Started](#getting-started)
- [Verifying SHA-256 checksums](#verifying-sha-256-checksums)

## Getting Started

Before installing the application, please make sure that you have all of the prerequisites installed locally.
* [ipfs](https://www.ipfs.io/)
* Visual Studio, [.NET Framework 4.6.1](https://www.microsoft.com/en-us/download/details.aspx?id=49982) or higher, or equivalent framework (such as [Mono](http://www.mono-project.com/))

When launching the application for the first time, you will see the following dialog;

![Demo Image](https://github.com/viperman1271/ipfs-pswmgr/blob/master/images/FirstRun.png)

If you've never setup the application on another computer, you can click "Setup New Account." This will generate everything you need to start adding passwords. Otherwise, you can import existing data files from another device.

__IMPORTANT__: Once you have configured the application, it is important to make a backup of these files. If you experience a data loss, and you haven't backed up the data files, your __data will be unrecoverable__.

## Verifying SHA-256 Checksums

**Windows**

```certUtil -hashfile ipfs-pswmgr-win64-v0-1-0.zip SHA256```

**Mac**

```shasum -a 256 ipfs-pswmgr-macosx-v0-1-0.zip```

**Linux**

```sha256sum ipfs-pswmgr-linux-v0-1-0.zip```