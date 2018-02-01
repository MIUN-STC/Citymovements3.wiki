# Make the clients use the default gateway
Edit server.conf:
```bash
nano /etc/openvpn/server.conf
```

Comment this line:
```
# push "redirect-gateway def1"
```


# Print OpenVPN log realtime
```bash
tail -f /var/log/openvpn.log
```