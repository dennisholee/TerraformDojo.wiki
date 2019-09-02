

## eDMZ (192.168.3.0/24)

Cloud NAT

## iDMZ (192.168.2.0/24)

### iDMZ Squid

```
sudo route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         192.168.3.1     0.0.0.0         UG    0      0        0 eth1
192.168.2.0     192.168.2.1     255.255.255.0   UG    0      0        0 eth0
192.168.2.1     0.0.0.0         255.255.255.255 UH    0      0        0 eth0
192.168.3.0     192.168.3.1     255.255.255.0   UG    0      0        0 eth1
192.168.3.1     0.0.0.0         255.255.255.255 UH    0      0        0 eth1
```


***Squid.conf***
```
# /etc/squid/squid.conf 
acl localnet src 192.168.2.0/24
http_access allow localnet

```
## Internal (192.168.1.0/24)

### Internal Squid

```
sudo route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         192.168.2.1     0.0.0.0         UG    0      0        0 eth1
192.168.1.0     192.168.1.1     255.255.255.0   UG    0      0        0 eth0
192.168.1.1     0.0.0.0         255.255.255.255 UH    0      0        0 eth0
192.168.2.0     192.168.2.1     255.255.255.0   UG    0      0        0 eth1
192.168.2.1     0.0.0.0         255.255.255.255 UH    0      0        0 eth1
```

***Squid.conf***
```
# /etc/squid/squid.conf 
cache_peer 192.168.2.2 parent 3128 0 no-query default
never_direct allow all

acl localnet src 192.168.1.0/24
http_access allow localnet
```

### Test Box
```
export https_proxy=http://192.168.1.2:3128
export http_proxy=http://192.168.1.2:3128

wget www.yahoo.com
```