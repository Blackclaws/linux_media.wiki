The CX24117 driver requires the "dvb-fe-cx24117.fw" firmware file.

Please DON'T email me asking for it (as it might be copyright protected).

Instead you could get it yourself (at your own risk) from the TBS Linux drivers (the command below is for v130506):

`dd if=<path_to>/tbs6981fe_driver.o.x86_64 of=dvb-fe-cx24117.fw bs=1 skip=10080 count=55486`

And place it in the right place, usually in /lib/firmware or /usr/lib/hotplug/firmware/


You should end up with something like this:

`00bb54e462c84c71c052b1812a1c7190  /lib/firmware/dvb-fe-cx24117.fw`
