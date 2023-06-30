Rockbox unfortunately does not support the Explicit metadata tag used in songs, however for the classic version of adwaitapod I have added a system that allows users to tag explicit songs in the filename and have the player acknowledge it with an icon.

## Setup

To set this up, take a song you wish to tag as explicit. Rename the file and place this 🅴 character at the very start. Rockbox is unable to read this character, so it wont be rendered anywhere in the system, however the theme can detect it and show the following results when playing our chosen file:

![Player showing an E icon](https://github.com/D0-0K/adwaitapod/blob/main/Screenshots/720x540/classic/light/ExplicitIcon.png?raw=true)