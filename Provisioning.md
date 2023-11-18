### Compatibility

* :white_check_mark: 2.2 | :white_check_mark: 2.1 | :white_check_mark: 2.0 | :no_entry: 1.9 | [...](Roadmap)

## Objective

Provide custom deployment options with QZ Tray

## Quick Start

1. Prepare environment for [[compiling]]
2. Prepare `provision.json` file
   ```json
   [
      {
         "description": "Configure log file size",
         "type": "property",
         "data": "log.size=2097152"
      }
   ]
   ```
3. Invoke `ant` with the provision file:
   ```bash
   ant -Dprovision.file=provision.json nsis
   ```
4. You now have a customized installer.

## Provision Types

[Certificate](#certificate) | [Property](#property) | [Preference](#preference) | [Script](#script) | [Software](#software) | [Remover](#remover)

### Certificate
Certificates are installed during the [`"phase": "startup"`](#phase) and write an entry to `allowed.dat` (e.g. `%APPDATA%\qz`) to avoid clicking "Remember this decision".

```json
[
   {
      "description": "Trusts a certificate",
      "type": "certificate",
      "data": "digital-certificate.txt"
   }
]
```

### Property
Properties are installed during [`"phase": "certgen"`](#phase) (during install) and writes a [properties entry](command-line#system-properties) to `qz-tray.properties` located in the installation directory. (e.g. `%PROGRAMFILES%\QZ Tray`)

```json
[
   {
      "description": "Disable logs",
      "type": "property",
      "data": "log.disable=true"
   }
]
```

### Preference
Properties are installed during [`"phase": "startup"`](#phase) and write a [properties entry](command-line#system-properties) to `prefs.properties` located in the user data directory (e.g. `%APPDATA%\qz`)

```json
[
   {
      "description": "Disable logs",
      "type": "property",
      "data": "log.disable=true"
   }
]
```

### Script
Script are run during [`"phase": "install"`](#phase) and allow granular customizations.  The script will be automatically copied into the installer.
* `data` Must point to a valid script file and may be relative or absolute in respect to the location of `provision.json`.
* `os` is recommended and never inferred.

```json
[
   {
      "description": "Shell script",
      "os": "linux|mac",
      "type": "script",
      "data": "my_script.sh"
   }
]
```

### Software
Software is run during [`"phase": "install"`](#phase) and will execute with the provided deployment arguments.
* `os` optional but will be assumed based on file extension
* `arch` is optional but strongly recommended
* `args` will automatically be split up on whitespace for convenience
   * ... if whitespace is needed, use `"arg1": "first arg"`, `"arg2": "second arg"`

Supported file types:
* Windows: `.exe`, `.msi`
* macOS: `.pkg`
* Linux: `.run`


```json
[
   {
      "description": "Install Notepad++",
      "type": "software",
      "os": "windows",
      "arch": "x86_64",
      "data": "npp.8.5.8.Installer.x64.exe",
      "args": "/S"
   }
]
```

### Remover
Remover is a task to uninstall other QZ Tray installations, which is especially helpful for [Company Branded](https://qz.io/docs/company-branded#build-qz-tray) builds to remove known-conflicting installs.
* `data` may be `qz`, or the application identifiers from the [Company Branded](https://qz.io/docs/company-branded#build-qz-tray) portal.
  * Example: `"data": "qz"` Shorthand for QZ branded installers)
  * Example: `"data": "Cherry Connect,cc-util,cc"` Long format, required for Company Branded builds.

```json
[
   {
      "description": "Remove QZ Tray",
      "type": "remover",
      "data": "QZ Tray,qz-tray,qz",
   }
]
```

## Phases

[Install](#install) | [Certgen](#certgen) | [Startup](#startup) | [Uninstall](#uninstall)

### Install

* The `"phase": "install"` will run run as a privileged account during QZ Tray installation, but **before** QZ Tray has been fully deployed to the system.

### Certgen

* The `"phase": "certgen"` will run as a privileged account during QZ Tray installation, but **after** QZ Tray has been fully deployed to the system.

### Startup

* The `"phase": "startup"` will run as ordinary user during the startup of QZ Tray.

### Uninstall

* The `"phase": "uninstall"` will run as as a privileged account during uninstallation of QZ Tray.

## Arch

Arch will designate which architecture to perform the step. 
* If not provided, `arch` will default to `"arch": "*"` and run on all systems.
* Multiple values may be provided: `"arch": "aarch64|riscv64"`

Supported values:
* Intel: `"arch": "x86_64"`
* ARM64: `"arch": "aarch64"`
* RISCV: `"arch": "riscv64"`

## OS

OS will designate which platform to perform the step. 
* If not provided, `os` will default to `"os": "*"` and run on all systems
   * Except [`software`](#software) installers, which will try to choose a sane value.
* Multiple values may be provided: `"os": "mac|linux"`

Supported values:
* Windows: `"os": "windows"`
* macOS: `"os": "mac"`
* Linux: `"os": "linux"`


