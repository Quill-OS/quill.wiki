## Could replacing the SD card improve performance?
TLDR: maybe

Long answer:

Some benchmarks of some SD cards

Very random green sandisk SD card:

![image](https://github.com/Kobo-InkBox/inkbox/assets/53944559/6c0bdb47-8026-451d-818a-c86d03c951f6)

Original kobo nia C SD card:

![image](https://github.com/Kobo-InkBox/inkbox/assets/53944559/8ae7f49d-5937-4377-9f41-205f25f29f3e)

Goodram SD card, pretty new one:

![image](https://github.com/Kobo-InkBox/inkbox/assets/53944559/478dc773-2409-41bd-87c0-eb78c940cac8)

Old tolino shine (so kobo glo) SD card:

![image](https://github.com/Kobo-InkBox/inkbox/assets/53944559/d5a17834-b2e4-47e5-9924-e8bbf3adc5e5)

So yes, ~7 year old SD card is slower than newer ones.
Could replacing it improve performance? It depends on the CPU limit for it, quality of PCB traces, even linux kernel version. So maybe.

## My device is slow, in htop I see squashfuse processes
I saw this on a kobo glo, not once on a kobo nia, so it's SOC dependent. if you want to fix it, consider creating the squashfuses with no compression at all ( this will decrease your available space... )

## My device boot is slow / everything is slow
consider disabling xorg, it takes some ram in the background at all times

## Xorg apps are slow
Don't expect anything from xorg apps, it's a miracle they work at all. If you want to fight with it, consider removing compression from squashfuses, it could help with loading time