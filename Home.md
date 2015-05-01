###Open Source Drivers for TBS cards
**Status - 1 May 2015**

Latest updates:
- Added TBS5922SE (thanks @beam)
- Merged latest official media tree.
- media_build repo updated.

***
- Added TBS6991 and TBS6991SE (needs testing - no CI support - i2c buses might be swapped)
- If you are going to test TBS6991 (non SE) please read [THIS](https://github.com/ljalves/linux_media/blob/latest/drivers/media/pci/saa716x/saa716x_budget.c#L2165)
- If it doesn't work for you, try playing with TBS6991_TSMODE (0 or 1)

***
- Added a clone of media_build repo that should always build with this tree: https://github.com/ljalves/media_build
- TBS6923 reported to be working (thanks Matthew).

***
- Added support for TBS6923 (testers needed).
- Many issues have been opened due to compilation fails. Before opening an issue reporting that kind of error first try to build the official media tree (http://www.linuxtv.org/wiki/index.php/How_to_Obtain,_Build_and_Install_V4L-DVB_Device_Drivers) and if you get the same error you should report it to the linux media mailing list (linux-media@vger.kernel.org).

***
- In consideration to the very small number (3) of people that keep supporting me on this project, I've merged the latest official media tree. Due to changes that the tda18212 driver suffered, some cards need to be re-tested again (I might have screwed something on the driver conversion). Affected cards:
 * TBS6284
 * TBS6280
 * TBS6220
 * TBS5880

- The motivation (and donations) to keep updating the media tree and adding new cards is very small.


**Currently supported cards:**
<br>
**PCIe**
<table>
    <tr> <th>Card</th><th>HW rev.</th><th>Status</th><th>PCIe bridge</th><th>Demod<br>Tuner</th> </tr>
    <tr> <td>TBS6280</td><td>saa7160 rev03</td><td>Working</td><td>SAA7160</td><td>2xCXD2820r<br>2xTDA18212</td> </tr>
    <tr> <td>TBS6281</td><td>saa7160 rev03</td><td>Working</td><td>SAA7160</td><td>2xSi2168-(A20/B40)<br>2xSi2158</td> </tr>
    <tr> <td>TBS6284</td><td>saa7160 rev02</td><td>Working</td><td>SAA7160</td><td>4xCXD2820r<br>4xTDA18212</td> </tr>
    <tr> <td>TBS6285</td><td>saa7160 rev02</td><td>Working</td><td>SAA7160</td><td>4xSi2168-(A20/B40)<br>4xSi2158</td> </tr>
    <tr> <td>TBS6922</td><td>All?</td><td>Working</td><td>SAA7160</td><td>TAS2100<br>AV201x</td> </tr>
    <tr> <td>TBS6923</td><td>All?</td><td>Working</td><td>SAA7160</td><td>TAS2101<br>AV201x</td> </tr>
    <tr> <td>TBS6925</td><td>All?</td><td>Working</td><td>SAA7160</td><td>STV0900AAC<br>STB6100</td> </tr>
    <tr> <td>TBS6980</td><td>All?</td><td>Working / in kernel</td><td>CX23885</td><td>CX24117<br>CX24132</td> </tr>
    <tr> <td>TBS6981</td><td>All?</td><td>Working / in kernel</td><td>CX23885</td><td>CX24117<br>CX24132</td> </tr>
    <tr> <td>TBS6982</td><td>All?</td><td>Working</td><td>SAA7160</td><td>2xTAS2101<br>2xAV2012</td> </tr>
    <tr> <td>TBS6982SE</td><td>All?</td><td>Working</td><td>SAA7160ET</td><td>2xTAS2101<br>2xAV2012</td> </tr>
    <tr> <td>TBS6984</td><td>r14<br>r20</td><td>Working</td><td>SAA7160</td><td>2xCX24117<br>2xCX24132</td> </tr>
    <tr> <td>TBS6985</td><td>All?</td><td>Working</td><td>SAA7160</td><td>4xTAS2101<br>4xAV2012</td> </tr>
    <tr> <td>TBS6991</td><td>All?</td><td>Testing needed (i2c buses might be swapped)</td><td>SAA7160</td><td>4xTAS2101<br>2xAV2012</td> </tr>
    <tr> <td>TBS6991SE</td><td>All?</td><td>Testing needed (i2c buses might be swapped)</td><td>SAA7160</td><td>4xTAS2101<br>2xAV2012</td> </tr>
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
    <tr> <td>TBS 5922SE</td><td>All</td><td>Working</td><td>CY7C68013</td><td>TAS2101<br>AV201x</td> </tr>
    <tr> <td>TBS QboxS2(5928)</td><td>All?</td><td>Added - testing needed</td><td> </td><td> </td> </tr>
    <tr> <td>TBS Qbox2CI(5980)</td><td>All?</td><td>Working</td><td> </td><td> </td> </tr>
    <tr> <td>TBS 5925</td><td>All?</td><td>Working</td><td> </td><td> </td> </tr>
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