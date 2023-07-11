Rockbox unfortunately does not support the Explicit metadata tag used in songs, however for the classic version of adwaitapod I have added a system that allows users to tag explicit songs in the filename and have the player acknowledge it with an icon.

## Setup

![Player showing an E icon](https://github.com/D0-0K/adwaitapod/blob/main/Screenshots/720x540/classic/light/ExplicitIcon.png?raw=true)

To set this up, take a song you wish to tag as explicit. Open your chosen song in a metadata editor, Easytag for example, and look for the "Comment" section of our song's metadata. We want to make sure the first 8 characters spell "explicit", it does not matter if the existing comment is kept after this. Once complete, save the file and in the player you should now see the above icon when playing a song tagged as explicit.

![eartag app in use](https://github.com/D0-0K/adwaitapod/blob/main/Wiki/explicit_icon_01.png?raw=true)