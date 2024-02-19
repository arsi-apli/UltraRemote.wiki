Unfortunately there are a lot of ways to do this, and you can also use different devices.
I'm using OpenVpn, so I'll use it in the examples.

# OpenVPN server
First it is necessary to create a network bridge in which there will be the local network adapter and tap0
## Ubuntu
In this case, we will create a bridge that contains only the local LAN adapter and TAP0 appends a script to the bridge that will call OpenVPN when it is started. Google knows everything, so I won't write how to do it..😉

## Ubuntu on Cloud
If you don't have a public IP address you can use the Cloud, just 1 core and the lowest RAM for a few euros. In this case, the OpenVPN server will be running on the Cloud, but you make a network bridge on the client in your local LAN and it will connect to the server.

## RPI
We also add only eth0

/etc/dhcpcd.conf

`denyinterfaces eth0`

`interface br0`

`static ip_address=192.168.18.70/24`

`static routers=192.168.18.1`

`static domain_name_servers=192.168.18.1 8.8.8.8`

`static domain_search=`

`noipv6`

## OpenWrt Luci
Network -> Interfaces-> Tab Devices -> br-lan -> Configure -> Bridge ports -> custom and write the text `tap0`

![obrázok](https://github.com/arsi-apli/UltraRemote/assets/22594510/8517bdec-6c59-459b-9175-21990ee40b2c)

## Windows
Install the OpenVPN GUI and make a network bridge between the LAN and the TAP adapter

![obrázok](https://github.com/arsi-apli/UltraRemote/assets/22594510/71b8b174-78e8-41f1-9fed-6e5d3e70ac6d)

For this to work you need to disable the firewall, if anyone has any idea how to configure the firewall to allow L2 in that bridge, please let me know..

## OpenVPN Server configuration
Generate your keys first, google is your friend..😁

**server.conf**

`# 192.168.18.70 - Set the same address as the bridge`

`# 192.168.18.230 192.168.18.240 - DHCP pool for clients`

`server-bridge 192.168.18.70 255.255.255.0 192.168.18.230 192.168.18.240`


`proto udp4`

`client-to-client`


`#disable on OpenWrt Luci`

`up "/etc/openvpn/up.sh"`

`# bind to ip`

`#local xxx.xxx.xxx.xxx`

`port 5194`

`dev tap0`

`ca /etc/openvpn/ca.crt`

`cert /etc/openvpn/server.crt`

`key /etc/openvpn/server.key`

`dh /etc/openvpn/dh.pem`

`# ns-cert-type server`

`comp-lzo`

`verb 3`

`ifconfig-pool-persist /etc/openvpn/ipp.txt`

`keepalive 10 120`

`persist-key`

`persist-tun`

`#log-append /tmp/openvpn.log`

**/etc/openvpn/up.sh**

`#!/bin/bash`

`brctl addif br0 tap0 || true`

`/usr/sbin/ifconfig tap0 up || true`

# OpenVPN Client
**client.conf**

`client`

`dev tap`

`proto udp`

`# enable if you use the cloud`

`#up "/etc/openvpn/up.sh"`

`remote set.address 5194`

`resolv-retry infinite`

`nobind`

`persist-key`

`persist-tun`

`ca ca.crt`

`cert client1.crt`

`key client1.key`

`comp-lzo`

`verb 3`



