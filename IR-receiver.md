**TBS6980 / TBS6981**

By default the cx23885 module comes up with the IR receiver disabled.

To enable it you need to add this option to your module (in modprobe.d):

`options cx23885 enable_885_ir=1`


**TBS6984**

As of today, IR receiver is not implemented for this card.
If you really, really need it, please fill in an enhancement issue!
