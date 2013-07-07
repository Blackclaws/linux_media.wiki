The CX24117 driver requires the "dvb-fe-cx24117.fw" firmware file.

Please DON'T email me asking for it (as it might be copyright protected).

Instead you could get it yourself (at your own risk):

`dd if=<path_to>/tbs6981fe_driver.o.x86_64 of=dvb-fe-cx24117.fw bs=1 skip=10080 count=55486`

And place it in the right place, usually in /lib/firmware or /usr/lib/hotplug/firmware/
