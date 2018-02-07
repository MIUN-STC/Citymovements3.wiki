# Status, Start, Stop
```
/etc/init.d/mosquitto status
/etc/init.d/mosquitto start
/etc/init.d/mosquitto stop
```


# Live mosquitto log
```
tail -f /var/log/mosquitto/mosquitto.log
```

# Test publish
```
mosquitto_pub -t 'my_topic' -m 'Hello World!' -u 'Username' -P 'Password' -p Port_Number
```