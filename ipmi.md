* https://www.gnu.org/software/freeipmi/
## freeipmi


```
$ pacman -Qo /usr/bin/ipmi-chassis
/usr/bin/ipmi-chassis is owned by freeipmi 1.4.5-1

ipmi-chassis -h 1.1.0.[1-7] --chassis-control=power-cycle
ipmitool -H 1.1.0.6 chassis bootparam set bootflag force_bios

ipmi-chassis -h 192.168.3.3[2-8] -u ADMIN -p ADMIN --chassis-control=power-up
ipmi-chassis -h 192.168.3.3[2-8] -u ADMIN -p ADMIN --chassis-control=power-down

ipmi-chassis -h 192.168.3.113 -u ADMIN -p ADMIN --get-status
ipmi-chassis -h 192.168.3.113 -u ADMIN -p ADMIN --chassis-control=power-down
ipmi-chassis -h 192.168.3.113 -u ADMIN -p ADMIN --chassis-control=power-up
ipmi-chassis -h 192.168.3.113 -u ADMIN -p ADMIN --chassis-control=hard-reset
ipmi-chassis -h 192.168.3.113 -u ADMIN -p ADMIN --chassis-control=power-cycle
ipmi-chassis -h 192.168.3.113 -u ADMIN -p ADMIN --chassis-control=soft-shutdown

ipmi-chassis -h 192.168.3.113 -u ADMIN -p ADMIN --get-system-restart-cause
ipmi-chassis -h 192.168.3.116 -u ADMIN -p ADMIN --get-power-on-hours-counter

ipmi-chassis -h 192.168.3.113 -u ADMIN -p ADMIN --chassis-identify=120
ipmi-chassis -h 192.168.3.113 -u ADMIN -p ADMIN --chassis-identify=turn-off
```

Minimal /etc/freeimpi/freeipmi/conf
```
username ADMIN
password ADMIN
```
