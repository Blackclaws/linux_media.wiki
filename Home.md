###Open Source Drivers for TBS cards
**Status - 22 Jul 2014**

**Please don't open issues requesting to support a specific card. If you really want/need the card included then just donate one because its the only way I can make it work**

Latest updates:
- TBS6281 working (merged to 'latest' branch <a href="https://github.com/ljalves/linux_media/tree/latest">Here</a>)
- TBS6285 need testing (test from 'latest' branch <a href="https://github.com/ljalves/linux_media/tree/latest">Here</a>)
- TBS5922 (TBS Qbox22) added (branch 'latest' <a href="https://github.com/ljalves/linux_media/tree/latest">Here</a>).
- TBS6284 working. Please test (branch 'latest' <a href="https://github.com/ljalves/linux_media/tree/latest">Here</a>).
- TBS6985 working. Please test (branch 'latest' <a href="https://github.com/ljalves/linux_media/tree/latest">Here</a>).
- TBS6984 working. More testers needed (branch 'latest' <a href="https://github.com/ljalves/linux_media/tree/latest">Here</a>).

**Currently supported cards:**
<br>
**PCIe**
<table>
    <tr> <th>Card</th><th>HW rev.</th><th>Status</th><th>PCIe bridge</th><th>Demod<br>Tuner</th> </tr>
    <tr> <td>TBS6280</td><td>saa7160 rev03</td><td><a href="https://github.com/ljalves/linux_media/issues/19">Working</a></td><td>SAA7160</td><td>2xCXD2820r<br>2xTDA18212</td> </tr>
    <tr> <td>TBS6281</td><td>saa7160 rev03</td><td><a href="https://github.com/ljalves/linux_media/tree/tbs6281">DVB-T and DVB-C working</a></td><td>SAA7160</td><td>2xSi2168-(A20/B40)<br>2xSi2158</td> </tr>
    <tr> <td>TBS6284</td><td>saa7160 rev02</td><td>Working</td><td>SAA7160</td><td>4xCXD2820r<br>4xTDA18212</td> </tr>
    <tr> <td>TBS6285</td><td>saa7160 rev03</td><td><a href="https://github.com/ljalves/linux_media/tree/tbs6281">In progress</a></td><td>SAA7160</td><td>4xSi2168-(A20/B40)<br>4xSi2158</td> </tr>
    <tr> <td>TBS6922</td><td>All?</td><td>Added - testing needed</td><td>SAA7160</td><td>TAS2100<br>AV201x</td> </tr>
    <tr> <td>TBS6925</td><td>All?</td><td>Added - testing needed</td><td>SAA7160</td><td>STV0900AAC<br>STB6100</td> </tr>
    <tr> <td>TBS6980</td><td>All?</td><td>Working / in kernel</td><td>CX23885</td><td>CX24117<br>CX24132</td> </tr>
    <tr> <td>TBS6981</td><td>All?</td><td>Working / in kernel</td><td>CX23885</td><td>CX24117<br>CX24132</td> </tr>
    <tr> <td>TBS6982</td><td>All?</td><td>Working</td><td>SAA7160</td><td>2xTAS2101<br>2xAV2012</td> </tr>
    <tr> <td>TBS6982SE</td><td>All?</td><td>Working</td><td>SAA7160ET</td><td>2xTAS2101<br>2xAV2012</td> </tr>
    <tr> <td>TBS6984</td><td>r14<br>r20</td><td>Working</td><td>SAA7160</td><td>2xCX24117<br>2xCX24132</td> </tr>
    <tr> <td>TBS6985</td><td>All?</td><td>Working</td><td>SAA7160</td><td>4xTAS2101<br>4xAV2012</td> </tr>
</table>
<br>
<br>
**USB**<br>
(thanks to CrazyCat)
<table>
    <tr> <th>Card</th><th>HW rev.</th><th>Status</th><th>USB bridge</th><th>Demod<br>Tuner</th> </tr>
    <tr> <td>TBS Qbox(5910)</td><td>All?</td><td>Added - testing needed</td><td> </td><td> </td> </tr>
    <tr> <td>TBS Qbox2(5920)</td><td>All?</td><td>Added - testing needed</td><td> </td><td> </td> </tr>
    <tr> <td>TBS Qbox22(5922)</td><td>All</td><td>Working</td><td>CY7C68013</td><td>TAS2100<br>AV201x</td> </tr>
    <tr> <td>TBS QboxS2(5928)</td><td>All?</td><td>Added - testing needed</td><td> </td><td> </td> </tr>
    <tr> <td>TBS Qbox2CI(5980)</td><td>All?</td><td>Added - testing needed</td><td> </td><td> </td> </tr>
    <tr> <td>TBS 5925</td><td>All?</td><td>Added - testing needed</td><td> </td><td> </td> </tr>
    <tr> <td>TBS 5880</td><td>All?</td><td>Added - testing needed</td><td> </td><td> </td> </tr>
    <tr> <td>TBS 5280</td><td>All?</td><td>Added - testing needed</td><td> </td><td> </td> </tr>
    <tr> <td>TBS 6220</td><td>All?</td><td>Added - testing needed</td><td> </td><td> </td> </tr>
</table>

<br>



Please refer to LinuxTV wiki page for more info about the build process:
[LinuxTV Wiki](http://www.linuxtv.org/wiki/index.php/How_to_Obtain,_Build_and_Install_V4L-DVB_Device_Drivers)

In addition to following the above instructions, TBS6980/1/4 owners will need to put a copy of the [CX24117 firmware](https://github.com/ljalves/linux_media/wiki/CX24117-firmware) in /lib/firmware/

***
[Installing and Upgrading](https://github.com/ljalves/linux_media/wiki/Installating)

[IR receiver](https://github.com/ljalves/linux_media/wiki/IR-receiver)
***
I would provide more open source drivers for the TBS cards, but to do so I need to have the real hardware (mostly to do some i2c sniffing).
***