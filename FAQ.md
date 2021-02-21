## What does this do?
This program prevents your computer to plug unwanted USB drives. Useful for using your computer in public.
## How does this protect?
While program is on, it constantly listens for injecting a USB. When detected, it ejects the USB and prompts a locked message.
## Is there a time for detecting?
It is 1 second default. You can change it in config file.
## Where is main folder?
You can find it in "AppData\Roaming\KardasLand AntiUSB". Config, language and password hash stored in there.
## Can I change language?
Of course, you can translate it via language file, if you are lucky, maybe there is a language pack already. Check out jar file for available packs.
## Can't others just disable lock?
Well, I've implemented a password based lock system. You can enable the lock or open application, but you can't disable without knowing the password.
## Okay, but can't they just kill the proccess?
Yeah, but it's in background. If you cover it like system service, you should be fine. And I bet they won't have that time for that.
## I forgot the password. Can you help me?
You can reset the password by deleting the folder "user/AppData/Roaming/KardasLand AntiUSB"
