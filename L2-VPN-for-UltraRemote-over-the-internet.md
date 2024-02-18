Unfortunately there are a lot of ways to do this, and you can also use different devices.
I'm using OpenVpn, so I'll use it in the examples.

# OpenVPN server
First it is necessary to create a network bridge in which there will be the local network adapter and tap0
## Ubuntu
In this case, we will create a bridge that contains only the local LAN adapter and TAP0 appends a script to the bridge that will call OpenVPN when it is started. Google knows everything, so I won't write how to do it..😉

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



