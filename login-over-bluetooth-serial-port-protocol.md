SPP is a limited serial implementation and I've found some issues with it that in my cobbling doesn't run bash with job control or emacs:


On the edison:

Add a ```/etc/systemd/system/bttty.service```

```
[Unit]
Description=Bluetooth Serial
[Service]
ExecStart=/usr/bin/rfcomm -r watch rfcomm0 1 /sbin/agetty --autologin root --login-pause --noreset --noclear rfcomm0 115200 linux

[Install]
WantedBy=multi-user.target
```

You can optionally advertise the service via SDP via ```/etc/systemd/system/btsdp.service```:

```
[Unit]
Description=let folks know we run an bluetooth SP on port 1
After=bluetooth.service
[Service]
Type=oneshot
ExecStart=-/usr/bin/sdptool add --channel=1 SP
[Install]
WantedBy=multi-user.target
```

Then start:

```systemctl start bttty```

and enable it for next boot.

```systemctl enable btty```

Add this to /etc/bluetooth/rfcomm.conf or run ```sudo rfcomm -r bind 1 98:4F:EE:XX:YY:ZZ```:

```
rfcomm1 {
        bind no;
        device 98:4F:EE:XX:YY:ZZ;
        channel 1;
        comment "Serial Port";
        }
```
