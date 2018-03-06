# Make the clients use the default gateway
Edit server.conf:
```bash
nano /etc/openvpn/server.conf
```

Comment this line:
```
# push "redirect-gateway def1"
```


# Live OpenVPN log
```bash
tail -f /var/log/openvpn.log
```


# Starting or stopping OpenVPN
```
/etc/init.d/openvpn start
/etc/init.d/openvpn stop
```

# Automatically set password on `.ovpn` files
```
...
askpass /path/to/password_file.txt
<ca>
-----BEGIN CERTIFICATE-----
...
```

# Automatically connect to VPN after boot
### Edit file `/etc/RC.local`
```
...
sudo openvpn /path/to/ca.ovpn
exit 0
``` 