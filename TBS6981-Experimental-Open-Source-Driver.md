How to build:

`~ $ git clone git://linuxtv.org/media_build.git`
`~ $ cd media_build`
`~/media_build $ git clone git@github.com:ljalves/linux_media.git -b cx24117 ./media`
`~/media_build $ cd media`
`~/media_build/media $ make -C ../v4l/`


Installing:

`~/media_build/media $ sudo make -C ../ install`
(reboot)

After rebooting, if you find module load errors like "module has wrong symbol version" means that there are still old modules from your previous media tree installation.

The best approach is to find them and remove them manually:
`$ find /lib/modules/`uname -r`/ -name "<problematic_module>"`

