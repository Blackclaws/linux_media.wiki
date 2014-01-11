###Open Source Drivers for TBS cards
**Status as of 11 Jan 2014**

**Currently supported cards:**
<table>
    <tr> <th>Card</th><th>HW rev.</th><th>Status</th><th>PCIe bridge</th><th>Demod/Tuner</th> </tr>
    <tr> <td>TBS6980</td><td>All?</td><td>Supported / in kernel</td><td>CX23885</td><td>CX24117</td> </tr>
    <tr> <td>TBS6981</td><td>All?</td><td>Supported / in kernel</td><td>CX23885</td><td>CX24117</td> </tr>
    <tr> <td>TBS6982</td><td>All?</td><td>Work in progress</td><td>SAA7160</td><td>TAS2101?</td> </tr>
    <tr> <td>TBS6982SE</td><td>All?</td><td>Supoported (branch <a href="https://github.com/ljalves/linux_media/tree/tbs6982se">tbs6982se</a>)</td><td>SAA7160ET</td><td>TAS2101 / AV2012?</td> </tr>
    <tr> <td>TBS6984</td><td>r14<br>r20</td><td>Supported<br>Not working</td><td>SAA7160</td><td>2xCX24117</td> </tr>
</table>
<br>
Please refer to LinuxTV wiki page for more info about the build process:
[LinuxTV Wiki](http://www.linuxtv.org/wiki/index.php/How_to_Obtain,_Build_and_Install_V4L-DVB_Device_Drivers)

In addition to following the above instructions, TBS6980/1 owners will need to put a copy of the [CX24117 firmware](https://github.com/ljalves/linux_media/wiki/CX24117-firmware) in /lib/firmware/

***
[Installing, Upgrading and TVHeadend](https://github.com/ljalves/linux_media/wiki/Installating,-Upgrading-and-Tvheadend)

[IR receiver](https://github.com/ljalves/linux_media/wiki/IR-receiver)
***
I would provide more open source drivers for the TBS cards, but to do so I need to have the real hardware (mostly to do some i2c sniffing).
***
**Donate**

Found the driver useful? Buy me a [beer](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=5SMU6YE5XG6JG).