# Install
```
sudo apt-get install libmosquitto-dev
```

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

# Test publish, subscibe
```
mosquitto_pub -u 'Username' -P 'Password' -p Port_Number -t 'my_topic' -m 'Hello World!'
mosquitto_sub -u 'Username' -P 'Password' -p Port_Number -t 'my_topic'
```