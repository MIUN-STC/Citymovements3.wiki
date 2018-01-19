# Make the clients use the default gateway
Edit server.conf:

    root@DietPi:~# nano /etc/openvpn/server.conf

Comment this line:

    # push "redirect-gateway def1"



# Print OpenVPN log realtime

    root@DietPi:~# tail -f /var/log/openvpn.log
