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