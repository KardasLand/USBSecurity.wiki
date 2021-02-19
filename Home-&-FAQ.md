Welcome to the USBSecurity wiki! You can find everything about USBSecurity application.

## What does this do?
This program prevents your computer to plug unwanted USB drives. Useful for using your computer in public.
## How does this protect?
While program is on, it constantly listens for injecting a USB. When detected, it ejects the USB and prompts a locked message.
## Is there a time for detecting?
It is between 3 and 5 seconds. You can't transfer a file within that time. We will keep updating, so it'll be lower eventually.
## Can't others disable lock?
Well, I've implemented a password based lock system. You can enable the lock or open application, but you can't disable without knowing the password.
## Okay, but can't they just kill the proccess?
Yeah, but it's in background. If you cover it like system service, you should be fine. And I bet they won't have that time for that.
## I forgot the password. Can you help me?
You can reset the password by deleting the folder "user/AppData/Roaming/KardasLand AntiUSB"
