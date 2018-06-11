Connect the Huawei E3372 to Raspberry PI 3.
It will take around 5 seconds until it shows up from `lsusb`.

    root@DietPi˜# lsusb
    Bus 001 Device 004: ...
    Bus 001 Device 005: ...
    Bus 001 Device 006: ID 12d1:1f01 Huawei Technologies Co., Ltd.
    Bus 001 Device 007: ...
    Bus 001 Device 008: ...

Install usb-modeswitch package.

    root@DietPi˜# apt install usb-modeswitch

Change ID:

    root@DietPi˜# sudo usb_modeswitch -J -v 12d1 -p 1f01 -c /etc/usb_modeswitch.conf 

[http://www.draisberghof.de/usb_modeswitch/parameter_reference.txt](http://www.draisberghof.de/usb_modeswitch/parameter_reference.txt)
> * HuaweiNewMode <0/1>      -J<br/>
> The standard for many newer Huawei devices. Sends a specific bulk message,
> but different target layouts may be reached with variants of that
> message; use MessageContent for these

The device should have following id:

    root@DietPi˜# lsusb
    Bus 001 Device 004: ...
    Bus 001 Device 005: ...
    Bus 001 Device 006: ID 12d1:14dc Huawei Technologies Co., Ltd.
    Bus 001 Device 007: ...
    Bus 001 Device 008: ...


[http://sk3gy.se/index.php/teknik/raspberry-pi-med-4g-uppkoppling](http://sk3gy.se/index.php/teknik/raspberry-pi-med-4g-uppkoppling)

### APN settings
`http://192.168.8.1/html/profilesmgr.html`
`internet.ts.m2m`