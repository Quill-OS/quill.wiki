Welcome to the Quill OS wiki!

## What is Quill?

Quill is an open-source, fully-functional standalone operating system
for some Kobo and Kindle eReaders. It makes use of Alpine Linux 3.10 and
a custom user interface based on the Qt framework. Here are some of its
features:

- Fully integrated KoBox X11 subsystem
- ePUB, PDF, picture and plain text display support
- Versatile configuration options for reading
- muPDF rendering engine for ePUBs and PDFs
- Wi-Fi support and web browser
- Encrypted storage with EncFS
- Fast dictionary & local storage search
- Dark mode
- Full factory reset option if needed
- Seamless update process
- VNC viewer app
- Search function
- 10 built-in fonts
- Auto-suspend
- Lock screen/passcode
- User-friendly experience

## Currently Supported Devices

- Kobo Mini N705
- Kobo Touch N905B
- Kobo Touch N905C
- Kobo Glo N613
- Kobo Aura (2nd Edition) N236
- Kobo Glo HD N437
- Kobo Nia N306 (version A see here:
  <https://github.com/Kobo-InkBox/inkbox/issues/47>  
    If the serial number on the PCB ends in 4C2, use the n306c image) 
- ~~Kobo Libra H2O N873~~ Previously supported? Needs work.
- Kindle Touch

## Installation

Please note that we take [**no
responsibility**](https://github.com/Kobo-InkBox/inkbox/blob/master/LEGAL.md)
should problems arise when you install Quill on your device.

1.  [Download the latest distribution
    image](http://23.163.0.39/bundles/inkbox/native/) for your device.
      
    To flash Quill to your eReader we need access to the internal
    microSD card.

    **Warning:** Be careful! There is a risk of causing **physical
    damage** to your device. When in doubt, search for disassembly
    guides online.
2.  Take off the back cover of your device and remove the internal
    microSD card. Confirm it has at least **4GB** capacity. Insert the
    card into your computer.
      
    **Warning:** If you proceed with the next steps using this card,
    **any data on your ereader will be permanently lost**. To prevent
    this, you can make a **full backup of the microSD card** or **use a
    different microSD card** instead.
3.  Use [balenaEtcher](https://www.balena.io/etcher) to flash the Quill
    image file to the card.   Alternately, use dd in the command line to copy the extracted image file to your card.

> NOTE: If you are experience problems using the `dd` command from the documentation, try unpacking the .xz archive before using dd to transfer to the microSD card. For example:

>`unxz inkbox-2.0-n236.xz`
 
>`dd if=inkbox-2.0-n236 of=/dev/sdd bs=1M status=progress`


4.  To setup InkBox, eject the microSD card from your PC and insert it
    in the ereader. Put the back cover on and power it on. It might take
    a while to boot, so be patient. Setting Quill up is easy; just
    follow the instructions on the screen.

## Update

Once the install has been done, it is strongly recommended to update to
the latest version if one is available.

[Download the latest
release](http://23.163.0.39/bundles/inkbox/native/update/) for your
device. Connect your ereader to your PC. Copy the `*.upd.isa` file to
`[onboard storage]/.inkbox`, eject the device, then unplug the USB
cable. Quill should prompt you with an update dialog. Click on
"Update". If you pressed "Cancel" by accident, you can continue by going
to `Settings -> Page 2 -> Update`. The Kobo will reboot and the update
process will begin.

**Note:** If your Kobo gets stuck for longer than 2 minutes on the
"Updating" screen and the dots no longer move, hold the power button for
10 seconds and restart the device. The update process should continue
normally.

## Community

Join the official [Matrix
space](https://matrix.to/#/#inkbox-os-project:matrix.org) or [Discord
server](https://discord.com/invite/uSWtWbY23m) if you'd like to chat a
bit.

## Current Development Goals

Quill's main developer currently plans to extend support to the Kobo
Clara HD. Tolino devices that are rebranded Kobos might work with some
images, or not.

## How to Help

Contributions to the the wiki and on
[GitHub](https://github.com/Kobo-InkBox/inkbox) are always welcome, as
well as donations on [PayPal](https://paypal.me/NicolasMailloux/) or
[LiberaPay](https://liberapay.com/tux-linux/).
