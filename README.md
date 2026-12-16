# optimisation-de-la-couche-distribution-et-securit-de-la-couche-acc-s
ceci va permettre de concevoir et configurer une architecture modèle d'entreprise

voici le bloc note pour chaque config:

[THEME-soutenanve.txt](https://github.com/user-attachments/files/36468511/THEME-soutenanve.txt)
CONFIGURATION DES VLAN

VLAN 10
name administration
ex

VLAN 20
name employe
ex

VLAN 30
name serveur
ex

VLAN 40
name voip
ex

VLAN 50
name invite
ex

VLAN 90
name management
ex

VLAN 99
name native
ex

R0
int loopback0 
ip add 10.10.10.10 255.255.255.255
ip route vers vlans et route flottante

int f0/0
ip add 10.0.0.1 255.255.255.252
no sh

int f0/1
ip add 10.0.0.5 255.255.255.252

ip dhcp excluded-add 192.168.10.1 

ip dhcp pool vlan10
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
domain-name cisco.com
ex

ip dhcp excluded-add 192.168.20.1
ip dhcp pool vlan20
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 8.8.8.8
domain-name cisco.com
ex

ip dhcp excluded-add 192.168.30.1
ip dhcp pool vlan30
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 8.8.8.8
domain-name cisco.com
ex

ip dhcp excluded-add 192.168.40.1
ip dhcp pool voice
network 192.168.40.0 255.255.255.0
default-router 192.168.40.1
dns-server 8.8.8.8
domain-name cisco.com
option 150 ip 10.10.10.10
ex

ip dhcp excluded-add 192.168.50.1
ip dhcp pool vlan50
network 192.168.50.0 255.255.255.0
default-router 192.168.50.1
dns-server 8.8.8.8
domain-name cisco.com
ex

ip dhcp excluded-add 192.168.90.1
ip dhcp pool vlan90
network 192.168.90.0 255.255.255.0
default-router 192.168.90.1
dns-server 8.8.8.8
domain-name cisco.com
ex

*SW-L3-gauche
int g1/0/1
no switchport
ip add 10.0.0.2 255.255.255.252
no sh

int g1/0/1
no switchport
ip add 10.0.0.6 255.255.255.252
no sh

telephony-service
max-dn 5
max-ephone 5
ip source 10.10.10.10 port 2000
auto assign 1 to 4
ephone-dn 4
number 104

+++++++++++++++
ROUTAGE INTER-VLAN & HSRP
=========================
route statique vers la loopback et flottante 
SW0

int vlan 10
ip add 192.168.10.2 255.255.255.0
standby 10 ip 192.168.10.1
standby 10 priority 110
standby 10 preempt
ip helper-add 10.10.10.10
description vlan-administration
ex

int vlan 20
ip add 192.168.20.2 255.255.255.0
standby 20 ip 192.168.20.1
standby 20 priority 110
standby 20 preempt
ip helper-add 10.10.10.10
description vlan-employe
ex

int vlan 30
ip add 192.168.30.2 255.255.255.0
standby 30 ip 192.168.30.1
standby 30 priority 110
standby 30 preempt
ip helper-add 10.10.10.10
description vlan-server
ex

int vlan 40
ip add 192.168.40.2 255.255.255.0
standby 40 ip 192.168.40.1
standby 40 priority 110
standby 40 preempt
ip helper-add 10.10.10.10
description vlan-voip
ex

int vlan 50
ip add 192.168.50.2 255.255.255.0
standby 50 ip 192.168.50.1
standby 50 priority 110
standby 50 preempt
ip helper-add 10.10.10.10
description vlan-invite
ex

int vlan 90
ip add 192.168.90.2 255.255.255.0
standby 90 ip 192.168.90.1
standby 90 priority 110
standby 90 preempt
ip helper-add 10.10.10.10
description vlan-management
ex

SW1

int vlan 10
ip add 192.168.10.3 255.255.255.0
standby 10 ip 192.168.10.1
standby 10 priority 100
standby 10 preempt
ip helper-add 10.10.10.10
description vlan-administration
ex

int vlan 20
ip add 192.168.20.3 255.255.255.0
standby 20 ip 192.168.20.1
standby 20 priority 100
standby 20 preempt
ip helper-add 10.10.10.10
description vlan-employe
ex

int vlan 30
ip add 192.168.30.3 255.255.255.0
standby 30 ip 192.168.30.1
standby 30 priority 100
standby 30 preempt
ip helper-add 10.10.10.10
description vlan-server
ex

int vlan 40
ip add 192.168.40.3 255.255.255.0
standby 40 ip 192.168.40.1
standby 40 priority 100
standby 40 preempt
ip helper-add 10.10.10.10
description vlan-voip
ex

int vlan 50
ip add 192.168.50.3 255.255.255.0
standby 50 ip 192.168.50.1
standby 50 priority 100
standby 50 preempt
ip helper-add 10.10.10.10
description vlan-invite
ex

int vlan 90
ip add 192.168.90.3 255.255.255.0
standby 90 ip 192.168.90.1
standby 90 priority 100
standby 90 preempt
ip helper-add 10.10.10.10
description vlan-management
ex

*INT DE GESTION SUR SW-niveau2: int vlan 90
ip add 192.168.90.5 255.255.255.0
ex
ip default-gateway 192.168.90.1

CONFIGURATION SPANNING-TREE ET DESIGNATION DU ROOT BRIDGE POUR CHAQUE VLAN
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
SW-couche3-0
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 4096
spanning-tree vlan 30 priority 4096
spanning-tree vlan 40 priority 4096
spanning-tree vlan 50 priority 4096
spanning-tree vlan 90 priority 4096

spanning-tree vlan 10,20,30 root primary
spanning-tree vlan 40,50,99 root secondary
ex

SW-couche3-1
spanning-tree mode rapid-pvst
spanning-tree vlan 40,50,99 root primary
spanning-tree vlan 10,20,30 root secondary
ex

SW-couche2(tous)
spanning-tree mode rapid-pvst

CONFIGURATION DU TRUNK ET ETHERCHANNEL
====================================

int range g1/0/4-5
channel-group 1 mode active
exit
int port-channel 1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,30,40,50,99,90


int range g1/0/2-3
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,30,40,50,99,90



int range f0/1-2
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,30,40,50,99,90






CONFIGURATION SWITCH-couche3
===========================
conf qos
-SW-niveau2
*ACTIVATION QOS ET AUTO-QOS POUR FAIRECONFIANCE AUX TELEPHONE IP
mls qos
int range f0/3-4
mls qos trust dscp
exit
*CONFIGURATION DE LA QOS POUR LES LIAISONS TRUNK
int range f0/1-2
mls qos trust dscp
ex

-SW-niveau3
*ACTIVATION DE GLOBALE-QOS ET DE LA CONFIANCE DSCP :
mls qos
int g1/0/1
mls qos trust dscp
exit

*FAIRE CONFIANCE AU MARQUAGE DSCP SUR PORT-CHANNEL:
int range g1/0/4-5
mls qos trust dscp
exit

R0
*IDENTIFIER LE TRAFIC VOIP:
class-map match-all VOIP_TRAFIC
match ip dscp ef
exit

policy-map QOS_POLICY_OUT
class VOIP_TRAFIC
priority percent 33
class class-default
fair-queue
exit
exit

*APPLIQUER LA POLICY-MAP SUR LES INTERFACES DE SORTIE
int f0/0
service-policy output QOS_POLICY_OUT
end

int f0/1
service-policy output QOS_POLICY_OUT
end


*ACL ET CLASSIFICATION
ip access-list extended ACL-VOIP
permit ip 192.168.40.0 0.0.0.255 any
ex
class-map match-all CLASS-VOICE
match access-group name ACL-VOIP
ex

*POLITIQ
policy-map POLICY-QOS
class CLASS-VOICE
set ip dscp ef
ex

class class-default
set ip dscp default
ex

interface range f0/1-2
service-policy input POLICY-QOS
exit


CONF INT ACCESS
+++++++++++++++++++++++++
int range f0/3-4
switchport mode access
switchport voice vlan 40
exit

int f0/3
switchport mode access
switchport access vlan 10
exit

int f0/4
switchport mode access
switchport access vlan 20
exit

int f0/5
switchport mode access
switchport access vlan 90
exit

int f0/6
switchport mode access
switchport access vlan 30
exit

SW-DROITE
int range f0/3-4
switchport mode access
switchport voice vlan 40
exit

int f0/3
switchport mode access
switchport access vlan 10
exit

int f0/4
switchport mode access
switchport access vlan 50
exit
 
*CONFIGURATION DU SERVEUR RADIUS
-ETAPES DE CONFIGURATION:
activer le modèle AAA(la securité aaa); ce qui permet d'activer la framework aaa sur le SW,
declarer le serveur radius
créer la methode d'authentification 802.1X pointant vers radius,
activer le controle système 802.1X à l'échelle globale
appliquer sur les ports/interfaces

SW1
aaa new-model
radius server Switch-Access1
address ip 192.168.90.5
key cisco95
ex
aaa authentication dot1x default group radiuss
dot1x system-auth-control

int f0/7
authentication port-control auto
dot1x pae authenticator


aaa new-model
radius server Switch-Access2
address ip 192.168.90.6
key cisco96
ex
aaa authentication dot1x default group radius
dot1x system-auth-control

int f0/6
authentication port-control auto
dot1x pae authenticator



*SECURITE DE COUCHE2(SW)
-SECURITE PORT
int range f0/3-7
switchport mode access
switchport port-security
switchport port-security maximum 3
switchport port-security violation shutdown
switchport port-security agin time 10
switchport port-security mac-address sticky

-SNOOPING DHCP
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40,50,90
ip arp inspection vlan 10,20,30,40,50,90
int range f0/1-2
ip dhcp snooping trust
ip arp inspection vlan 10,20,30,40,50,90
int range f0/3-7
ip dhcp snooping limit rate 10
ip arp inspection limit rate 10
ex

-INSPECTION ARP
ip dhcp snooping
ip dhcp snooping vlan 10
ip arp inspection vlan 10
int f0/5
ip dhcp snooping trust
ip arp inspection vlan 10

*SECURITE STP
int range f0/3-7
switchport mode access
spanning-tree portfast
spanning-tree bpduguard enable

int range f0/3-7
switchport mode access
spanning-tree portfast
spanning-tree bpduguard enable


