_*I must say, I'm very happy that my NX2000 has 1080p60 capabilities and at the same time I'm MAD with Samsung for hiding this.*_

_Nevermind, lets go for the tutorial._

_Once again, conect to the camera using Telnet_

_Search for the list provided by using 'prefman info 1' for the string containing 'APPPREF_MOV_SIZE_NX2000'_

_Now lets check some things._

<pre>nx2000:/# prefman get 1 0x490 l
[application] in memory:


 value = 3 (0x00000003)</pre>

_Value 3, that means that 3 corresponds to 810p24, since was the video resolution that was set at the time in the menu._

To change it, we must use the command 'prefman set'

<pre>nx2000:/# prefman set 1 0x490 l 0
[application] in memory:
value = 0 (0x00000000)

nx2000:/#</pre>

_After testing from 1 to 9, I have found the list for each number and it respective resolution_

* 1 = 1080p30
* 2 = 240p30
* 3 = 810p24
* 4 = 720p60
* 5 = 720p30
* 6 = 480p30
* 7 = For Sharing
* Any number <7 = 240p30 = No use = Not correspondent to any resolution.

_So, okay, 1 to 7, fine thats good. Then I thought, what about 0?_

_Well, now thats the thing. For my surprise... 0 corresponds to *1080p60*!!!_
_Yes my friends, our camera has 1080p60 Capabilities! This together with unlimited recording time, is great for many things!_

_*Now I can't guarantee that it will record without any errors, I'll report everything that I find for now on.*_
