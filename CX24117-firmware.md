The CX24117 driver requires the "dvb-fe-cx24117.fw" firmware file.

Please DON'T email me asking for it (as it might be copyright protected).

Instead you could get it yourself (at your own risk) from the TBS Linux drivers (the command below is for v130506):

`dd if=<path_to>/tbs6981fe_driver.o.x86_64 of=dvb-fe-cx24117.fw bs=1 skip=10080 count=55486`

And place it in the right place, usually in /lib/firmware or /usr/lib/hotplug/firmware/


You should end up with something like this:

`00bb54e462c84c71c052b1812a1c7190  /lib/firmware/dvb-fe-cx24117.fw`

## Alternative firmware version

The TBS Windows driver contains a different version of the firmware, but it is not yet known what the differences are.  All versions of the TBS Windows drivers from 2.0.1.3 (December 2011) to 2.0.1.6 contain the same firmware version.  It can be extracted as follows:

    wget http://www.tbsdtv.com/download/document/tbs6981/tbs6981-windows-driver_v2.0.1.6.zip
    unzip -cq tbs6981-windows-driver_v2.0.1.6.zip tbs6981_x86/TBS6981.sys | dd bs=1 skip=166120 count=55352 of=dvb-fe-cx24117.fw

This should give the following checksum:

    96ae79acb8e51d90c90fa9759a1ce9df  /lib/firmware/dvb-fe-cx24117.fw
