**_Using telnet to connect to the camera, use prefman to fetch the hexadecimal codes and change the value to enable it._**

<pre>nx2000:/# prefman info 1_
------------------------------------------------
     _Offset    Size    Name    [application]
------------------------------------------------
 0x00000308    0004    APPPREF_B_DISABLE_MOVIE_REC_LIMIT</pre>

_Now lets check the status of this application_

<pre>nx2000:/# prefman get 1 0x308 l
[application] in memory:


 value = 0 (0x00000000)</pre>

_Ok, it was obvious that it would be disabled, otherwise we would not getting in such trouble for nothing, right? Time to change this!_

_Once again, use "prefman set" command_

<pre>nx2000:/# prefman set 1 0x308 l 1
[application] in memory:
value = 1 (0x00000001)</pre>

_Now, check again for the status_

<pre>nx2000:/# prefman get 1 0x308 l
[application] in memory:


 value = 1 (0x00000001)</pre>

_Value = 1 means that its enabled! Great!_

**_**Thats it! Reboot the camera and enjoy your eternal recordings!**_**

**_**Remember to format your SD using exFAT for files above 4GB.**_**

**_**Pro Tip, be careful with heating, recording for a long period may damage your camera internal components. Use with caution.**_**
