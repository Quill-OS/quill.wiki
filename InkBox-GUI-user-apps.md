![[QtFrotz](https://github.com/Kobo-InkBox/QtFrotz) user application
running on a Kobo Libra
H2O](QtFrotz_on_Kobo_Libra.png "QtFrotz user application running on a Kobo Libra H2O")
This page describes the internals of InkBox GUI's user applications
feature.

## Description

This GUI feature permits the user to run digitally signed external Qt/FB
applications available at
<https://github.com/Kobo-InkBox/user-applications> or
<http://pkgs-inkbox.duckdns.org:25560/applications>.  
User applications in are executed in their own chroot jail as an
unpriviledged user, to prevent external access to parts of the
filesystem and increase security. They are also mounted read-only, with
some exceptions.

## Installation
Just extract the application to where you mounted the ereader via USB in the `.apps` folder. Your `.apps` folder should look like:
- `.apps.json` - optional, should generate itself after uploading your first app
- `koreader` - folder that you extracted, inside it are
  - `koreader` - folder in which should be nothing when you attach it as a usb device. Don't put things in here
  - `app.json` - file that contains data about the app
  - `koreader.isa` - compressed app package
  - `koreader.isa.dgst` - signed key for the app

This is how it should look. Check it if your program extracted it in that way

## Application package

### Contents

App packages have the `.isa` extension. Signature files (digests) have
the `.isa.dgst` extension. A standard application package layout will
look like this:

    .
    ├── app-bin
    │   └── SampleApp
    │   └── SampleApp.sh
    ├── app-data
    ├── app-lib
    │&nbsp;&nbsp; └── libzip.so
    ├── app-misc
    │   └── SampleApp.png
    ├── app-temp
    ├── dev
    ├── etc
    ├── mnt
    ├── proc
    ├── usr
    ├── sys
    ├── system-bin
    ├── system-lib
    └── system-onboard

#### `app-bin`

This directory contains the application's binaries.  
<b>Note:</b> The application's main binary must have the same name as
the application's name, matching case. For example, if your app is
called `SampleApp`, the main binary must be called `SampleApp`.  
Applications can access this location at `/app-bin`.

#### `app-data`

This directory contains the only read-write part of the extension
package. It is actually a bind mount of the related path
`.apps-data/`<app-name> in the exported USB mass storage. Applications
can store their user data, such as preferences, files and statistics,
there.  
Applications can access this location at `/app-data`.

#### `app-lib`

This directory contains the libraries the application needs to have to
function properly. If it is based on Qt, there is no need to bundle it
in there, as it will be provided in the `system-lib` directory. In this
example, the application requires `libzip.so`, so it has been put there.
`LD_LIBRARY_PATH` environment variable is automatically adjusted by the
main launch script.  
Applications can access this location at `/app-lib`.

#### `app-misc`

This directory contains miscellanous data about the application, such as
its icon.

#### `app-temp`

This directory contains a mounted `tmpfs` filesystem that the
application can use to store temporary data, such as files, sockets or
cache. Please note that the maximum storage space in this directory is
32 MiB, considering the low RAM amount the devices InkBox OS runs on
generally have.

#### `sys`

This directory contains a mounted `sysfs` filesystem used by the chroot.

#### `dev`

This directory contains a mounted `devtmpfs` filesystem used by the
chroot.

#### `proc`

This directory contains a mounted `proc` filesystem used by the chroot.

#### `etc`

This directory contains a mounted `tmpfs` filesystem used by the chroot.

#### `mnt`

This directory contains a mounted `tmpfs` filesystem used by the chroot,
namely for printing to the framebuffer.

#### `usr`

This directory contains a mounted `tmpfs`. It's needed because of time
zones.

#### `run`

This directory contains a mounted `tmpfs`. Only needed if additional
input devices are needed (udev).

#### `system-lib`

This directory contains the system's Qt libs and are made available so
that the application can launch.  
Applications can access this location at `/system-lib`.

#### `system-bin`

This directory contains the system's binaries made available to the
application (e.g. BusyBox).  
Applications can access this location at `/system-bin`.

### GUI launch process

The main Qt GUI will launch the application in the chroot jail as an
unpriviledged user, based on its JSON file's `ExecPath` property. Once
the program has finished running, the GUI will restart itself.

## JSON application descriptor file

The `app.json` file, located outside of the main application package but
extracted in the same folder, contains information about the
application, how to run it and what system features it requires that
will be parsed by the GUI. A sample `app.json` may look like this:

    {
      "app": {
        "Author": "John Doe",
        "AuthorContact": "johndoe@johndoe.com",
        "Enabled": true,
        "ExecPath": "/app-bin/SampleApp",
        "IconPath": "/app-misc/SampleApp.png",
        "Name": "SampleApp",
        "SupportedDevices": [ "all" ],
        "RequiredFeatures": [ 1 ],
        "Version": "0.1-testing"
      }
    }

### Properties

#### `Author`

Property containing the application author's name.

#### `AuthorContact`

Property containing the application author's contact e-mail address or
the application's issue tracker link.

#### `Enabled`

Property containing the application's current status in the main GUI. A
standard application package's JSON descriptor file's `Enabled` property
should always be set to `true`. The main GUI will take care of changing
this value based on user interaction.

#### `ExecPath`

Property containing the path to the main application's launch script.
The recommended location for it is at `/app-bin/SampleApp.sh`. See the
[related section below](#Application_launch_script "wikilink") for more
details.  
<b>Note:</b> This path must be an absolute path, that is, the path used
in the chroot to launch the app.

#### `IconPath`

Property containing the path to the main application's icon.

#### `Name`

Property containing the name of the main application. It can be a full
string with spaces.

#### `SupportedDevices`

Property containing an array of the application's supported devices.
This can be, for example, `[ "n236", "n437", "n306" ]`. If the
application aims to support every device InkBox OS has been ported to,
this property must contain the following array: `[ "all" ]`.

#### `RequiredFeatures`

Property containing an array of the application's required features.
<i>Features</i> are functions of InkBox OS that are not always available
based on user interaction (e.g. Wi-Fi connection). Below is a list of
features that this property supports.

<table>
<tbody>
<tr class="odd">
<td style="width: 139px;"><p><strong>Feature
identifier</strong></p></td>
<td style="width: 505px;"><p><strong>Description</strong></p></td>
</tr>
<tr class="even">
<td style="width: 139px;"><p><strong>0</strong></p></td>
<td style="width: 505px;"><p>Wi-Fi connection required</p></td>
</tr>
<tr class="odd">
<td style="width: 139px;"><p><strong>1</strong></p></td>
<td style="width: 505px;"><p>Rooted kernel required</p></td>
</tr>
<tr class="even">
<td style="width: 139px;"><p><strong>2</strong></p></td>
<td style="width: 505px;"><p>Pseudoterminal support
(<code>/dev/ptmx</code>, <code>/dev/pts</code>) required</p></td>
</tr>
<tr class="odd">
<td style="width: 139px;"><p><strong>3</strong></p></td>
<td style="width: 505px;"><p>Support for more input devices</p></td>
</tr>
<tr class="even">
<td style="width: 139px;"><p><strong>4</strong></p></td>
<td style="width: 505px;"><p>Brightness control access</p></td>
</tr>
<tr class="odd">
<td style="width: 139px;"><p><strong>5</strong></p></td>
<td style="width: 505px;"><p>Screen rotation control access</p></td>
</tr>
<tr class="even">
<td style="width: 139px;"><p><strong>6</strong></p></td>
<td style="width: 505px;"><p>Debug file system access (for experimental
features, like USB host mode)</p></td>
</tr>
<tr class="odd">
<td style="width: 139px;"><p><strong>7</strong></p></td>
<td style="width: 505px;"><p>System onboard storage access (exported at
<code>/system-onboard</code>)</p></td>
</tr>
<tr class="even">
<td style="width: 139px;"><p><strong>8<br />
</strong></p></td>
<td style="width: 505px;"><p>Enable audio daemon communication for the
user app<br />
</p></td>
</tr>
<tr class="odd">
<td style="width: 139px;"><p><strong>9<br />
</strong></p></td>
<td style="width: 505px;"><p>System onboard storage access (exported at
<code>/system-onboard</code>) but with access to other user apps. Don't
use this option with 7<br />
</p></td>
</tr>
</tbody>
</table>

A simple array for this property may be, for example, `[ 0, 1 ]`. If the
application requires no OS features, the array must be empty: `[ ]`.

## Application launch script

This file is the script that will be run (as an unpriviledged user) by
the main GUI when the application is launched. It will be interpreted by
`busybox ash`, thus, no `bash`-style extensions like arrays are
supported.  
This script, to ensure the application will launch and run properly,
needs to meet the following requirements:

- Its shebang (first line of the script) needs to be `#!/system-bin/sh`.
- The dynamic linker (`/system-lib/lib/ld-linux-armhf.so.3`) must be
  invoked first instead of directly executing the application's binary,
  otherwise it might not run.

Below are sample launch scripts you can use to set up your own GUI user
application.

- For a Qt application:

<!-- -->

    #!/system-bin/sh

    env -i DEVICE="${DEVICE}" DEVICE_CODENAME="${DEVICE_CODENAME}" QT_FONT_DPI=${QT_FONT_DPI} PATH="/app-bin:/system-bin" LD_LIBRARY_PATH="/system-lib/lib:/system-lib/qt/lib:/app-lib" QT_QPA_PLATFORM="kobo" /system-lib/lib/ld-linux-armhf.so.3 /app-bin/SampleApp

- For a non-Qt application:

<!-- -->

    #!/system-bin/sh

    env -i DEVICE="${DEVICE}" PATH="/app-bin:/system-bin" LD_LIBRARY_PATH="/system-lib/lib:/app-lib" /system-lib/lib/ld-linux-armhf.so.3 /app-bin/SampleApp

## Backend setup

The service `gui_apps` in the main root filesystem manages the setup of
user applications.

## Example debugging commands

Enter the chroot

    env DEVICE="$(cat /opt/inkbox_device)" DEVICE_CODENAME="$(/bin/kobo_config.sh)" LD_LIBRARY_PATH="/lib:system/lib" PATH="/system-bin:/app-bin"  system/bin/unshare -p -P /mnt/onboard/onboard/.apps/feathernotes/feathernotes/proc -- system/lib/ld-musl-armhf.so.1 system/bin/chroot --userspec=user:user /mnt/onboard/onboard/.apps/feathernotes/feathernotes/ /system-bin/sh

Regular launch

    env PATH="/app-bin:/system-bin" LD_LIBRARY_PATH="/system-lib/lib:/system-lib/qt/lib:/app-lib" QT_QPA_PLATFORM="kobo:debug:mouse" QT_PLUGIN_PATH="/system-lib/qt/plugins/" QT_LOGGING_RULES=qt.qpa.*=true QT_DEBUG_PLUGINS=1 /system-lib/lib/ld-linux-armhf.so.3 /app-bin/feathernotes.bin

Launch with strace and all Qt debug informations:

    env PATH="/app-bin:/system-bin" LD_LIBRARY_PATH="/system-lib/lib:/system-lib/qt/lib:/app-lib" QT_QPA_PLATFORM="kobo:debug:mouse" QT_PLUGIN_PATH="/system-lib/qt/plugins/" QT_LOGGING_RULES=qt.qpa.input=true QT_DEBUG_PLUGINS=1 /app-bin/resources/strace -o /app-data/strace.txt /system-lib/lib/ld-linux-armhf.so.3 /app-bin/feathernotes.bin
