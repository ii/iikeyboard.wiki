Welcome to the iikeyboard wiki!


Serial login:
```
sudo screen /dev/ttyUSB0 115200
```
```
cat <<EOF > /etc/opkg/base-feeds.conf 
src/gz all http://repo.opkg.net/edison/repo/all
src/gz edison http://repo.opkg.net/edison/repo/edison
src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32
EOF
opkg update
opkg install python-pip
opkg install bluez5-obex bluez5-dev bluez5-testtools bluez-hcidump
cp /etc/bluetooth/main.conf /etc/bluetooth/main.conf.bak
cat <<EOF > /etc/bluetooth/main.conf
[General]
Name='iigadget'
DeviceID = usb:1209:CAFE:0002
EOF
```


```
wpa_cli -i wlan0 remove_network all
wpa_cli save
systemctl enable connman 
systemctl start connman
connmanctl  enable wifi
connmanctl services
*A  cloudfront           wifi_00904c112233_636c6f756466726f6e74_managed_psk
    hippiehacker.net     wifi_00904c112233_6869707069656861636b65722e6e6574_managed_psk
cat <<EOF > /var/lib/connman/cloudfront.config
[service_wifi_784b87a9e70d_636c6f756466726f6e74_managed_psk]
Type = wifi
Security = wpa2
Name = cloudfront
Passphrase = PASSWORD
EOF
```

```
connmanctl enable bluetooth
curl https://bootstrap.pypa.io/ez_setup.py | python
pip install ipython #for debugging
pip install evdev
pip install PyBlueZ
```

```
pip install dbus-python
fails due to lacking setup.py
cd /tmp/pip-build-root/dbus-python
chmod +x configure
./configure
make install
```

We need to run bluetoothd with --noplugin=input so we can grab the interrupt.

```
# Copy bluetooth service into etc so we can modify it
cp /lib/systemd/system/bluetooth.service /etc/systemd/system
sed -i -e 's:bluetoothd:bluetoothd --noplugin=input:' /etc/systemd/system/bluetooth.service
systemctl disable bluetooth
systemctl enable bluetooth
systemctl daemon-reload
systemctl restart bluetooth
systemctl status Bluetooth
● bluetooth.service - Bluetooth service
   Loaded: loaded (/etc/systemd/system/bluetooth.service; enabled)
   Active: active (running) since Thu 2015-04-23 17:15:27 PDT; 11s ago
     Docs: man:bluetoothd
 Main PID: 10793 (bluetoothd)
   Status: "Running"
   CGroup: /system.slice/bluetooth.service
           └─10793 /usr/lib/bluez5/bluetooth/bluetoothd --noplugin=input
```

```
opkg install git
git clone https://github.com/hh/btk.git
cd btk
ls
git branch -a
git checkout kb_pin_entry
python agent.py
bg
```

```
root@eddiebetter:~# cat /etc/systemd/system/btk.service  | grep -v \#
[Unit]
Description=keyboard service
Requires=bluetooth

[Service]
ExecStart=/home/root/btk.sh

[Install]
WantedBy=multi-user.target
root@eddiebetter:~# cat btk.sh 
#!/bin/sh
cd /home/root/btk
python agent.py
```