# How to disassemble the device?

Described primarily for the kobo nia, but guides found here apply for other devices too

*at your own risk, obviously*

power off your device ( completely, not only sleep )

## Choose your tool

ordered by best to worst

Overall notes:
- Specialised tools will perform better, obviously
- metal tools have a potential of damaging the case
- be gentle
- the first opening will always be the hardest

### Opening picks

<img src="https://github.com/Kobo-InkBox/inkbox/assets/53944559/f29eb23a-5ac4-491d-b2ce-b20a0e1400a4" alt="d8be0e6befb92446402f1e904e5460e2.png" width="183" height="183">

- can be too soft for the first opening

### Opening Tool

<img src="https://github.com/Kobo-InkBox/inkbox/assets/53944559/a8579bd8-d0aa-4199-a9e0-e6f4f2fd02b2" alt="ec40955065ecae8f685561225d5e6795.png" width="180" height="180">

- I wasn't able to use it on the nia, but I heard others could, so you can try too

### IFixit Jimmy

<img src="https://github.com/Kobo-InkBox/inkbox/assets/53944559/028931e9-3906-4075-be17-88f8723f5a47" alt="649d67fbbd2803c487fa6558150074b6.png" width="180" height="180">

- Szybet's favorite
- can damage the plastic case if you try too hard
- it's just like opening picks but harder

### Not specialised tools

- flat, hard plastic ( a credit card, maybe )
- a flat screw driver ( will damage the case )
- fingernails ( one guy did it like that, it will hurt...? )
- knife ( metal, will damage the device )

## Opening it

Look up how the device looks in the inside

<img src="https://github.com/Kobo-InkBox/inkbox/assets/53944559/2abe4f8e-52af-4f03-9448-9c84d0adf114" alt="rge.png" width="395" height="302">

You need to avoid the places where the flex cable is near the edge, where the button is and where the usb port is.

As for opening it, just look up some videos on yt, me describing it is pointless... Videos like this one:
https://youtu.be/WDfli2lrxQE?t=74

As for the kobo nia, keep in mind it's being opened by removing the back plate on the back, nothing more, the screen stays in place.

## After opening it

Now you have 2 paths to follow:

- The safer one after, but harder to do:
    - with a **plastic** tool, disconnect the battery connector ( it goes up )
    - click the power button for a few seconds
    - Now if you drop anything metal into the circuit, it won't short and burn your house down. Still don't do it, you could break something off. Don't even touch it, electro static charge and stuff
- Dangerous but faster and more practical
    - nothing, just don't touch anything, don't do anything weird, don't drop anything.

Now disconnect the sd card. The first time it will be hard to pull out, be gentle and be sure of what are you doing.

Remember to make a backup of the original sd card.

If you are an advanced user, consider replacing the waveform
https://github.com/Szybet/eink-waveforms

# Notes for other devices
### Tolino shine
- A lot of glue, the front is very fragile...

# FAQ
### what's a flex cable? I know what a button and a usb port are
Flex cables are the orange things on the PCB. They are sensitive and easily damaged. For the kobo nia it's this one:

![image](https://github.com/Kobo-InkBox/inkbox/assets/53944559/39872d6b-9bce-4e03-b812-cb8292046fe2)

### avoid them, so make sure I don't stick picks/nails/things in there, and don't touch them, right? 
Yes, while opening avoid those fragments of the case

### I did watch some kobo disassembly videos, and someone had gloves. is that necessary, if I do a lot of things by touch? 
1. Don't touch anything you don't need to
2. Anti static gloves are good if you have them, if you don't just go touch some ground ( electrical one, not the dirt )

### I can see they're prying. it looked like a lot started at the corner. i think someone said start by the power button, but that's wrong, right?
1. near the corner, not exactly by the corner. The corners doesn't have so much support so it's easier to open them first
2. You can damage things that are near or in the edge by poking them, obviously. So yes, avoid those places

### which part is the battery connector? maybe skip that step for me
The cable that goes out of the battery, for the nia it's this one:

![image](https://github.com/Kobo-InkBox/inkbox/assets/53944559/9143e9f2-f92c-4912-825d-65be7a5a7367)

### I guessed a wave form is the type of electric current that changes the ink, and I just looked it up.  it seems like it's a physical device that controls the electric current that changes the ink, right?
We name the waveform the calibration for your screen. It's different from device to device. If you would reed the INSTALL file, you would know that having a wrong calibration for your screen can damage it. If you don't know what the `Szybet/eink-waveforms` is talking about, skip the step. It's not needed, it will work for 99.99% of the time anyway. It's a risk, but a small one, so just be aware of it. Once again, everything *at your own risk, obviously*