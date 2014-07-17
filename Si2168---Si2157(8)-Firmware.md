# Si2168-A20
wget http://www.tbsdtv.com/download/document/tbs6281/tbs6281-t2-t-driver_v1.0.0.6.zip

unzip tbs6281-t2-t-driver_v1.0.0.6.zip

dd if=tbs-6281_x64/tbs6281_64.sys of=dvb-demod-si2168-a20-01.fw count=28656 bs=1 skip=1625088

md5sum:

32e06713b33915f674bfb2c209beaea5  /lib/firmware/dvb-demod-si2168-a20-01.fw

# Si2168-A30 and Si2158-A20
Download: http://www.tt-downloads.de/bda-treiber_4.2.0.0.zip

Extract firmware from file ttTVStick4400_64.sys in the zip (MD5 sum below):

0276023ce027bab05c2e7053033e2182  ttTVStick4400_64.sys

dd if=ttTVStick4400_64.sys ibs=1 skip=211216 count=17576 of=dvb-demod-si2168-a30-01.fw

dd if=ttTVStick4400_64.sys ibs=1 skip=200816 count=3944 of=dvb-tuner-si2158-a20-01.fw


# Si2168-B40

wget http://palosaari.fi/linux/v4l-dvb/firmware/Si2168/dvb-demod-si2168-02.fw

This one can be renamed to dvb-demod-si2168-b40-01.fw