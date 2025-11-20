# Création de la config de base:
## Schéma topologie:

<img width="1015" height="432" alt="image" src="https://github.com/user-attachments/assets/32d439c3-8c9d-4445-9bf7-a1f2ab7f8ea4" />

## RT-01

```
en
conf t
hostname RT-1
ip domain-name formation.lab

line console 0
 logging synchronous
 exit

int g0/1
 description WAN
 ip add dhcp
 ip nat outside
 no shut
 exit

int g0/0
 description LAN
 ip add 10.1.0.254 255.255.255.0
 ip nat inside
 duplex full
 speed 100
 no shut
 exit

ip access-list standard ACL_NAT
 permit 10.1.0.0 0.0.0.255
 exit

ip nat inside source list ACL_NAT interface g0/1 overload

ip dhcp pool POOL_LAN
 network 10.1.0.0 255.255.255.0
 dns-server 1.1.1.1
 default-router 10.1.0.254
 exit

ip dhcp excluded-address 10.1.0.1 10.1.0.50
ip dhcp excluded-address 10.1.0.100 10.1.0.254

end
wr
```

Normalement nous pouvons ping `1.1.1.1` depuis l'intérieur et l'extérieur.

```
ping 1.1.1.1
ping 1.1.1.1 source g0/0
```  
## SW-01

```
en
conf t
hostname SW-1
ip domain-name formation.lab

line console 0
 logging synchronous
 exit

no ip routing

int vlan 1
 ip address 10.1.0.241 255.255.255.0
 no shut
 exit

ip default-gateway 10.1.0.254

end
wr
```
Nous pouvons aussi `ping 1.1.1.1` pour vérifier

## IT-01

```
auto eth0
iface eth0 inet static
	address 10.1.0.1
	netmask 255.255.255.0
	gateway 10.1.0.254
	up echo nameserver 1.1.1.1 > /etc/resolv.conf
```

## RED-1

Dans le dossier `/etc/netplan/50-cloud-init.yaml`

````
network:
  version: 2
  ethernets:
    ens3:
      addresses:
        - 10.1.0.100/24
      gateway4: 10.1.0.254
      nameservers:
        addresses: [1.1.1.1]


