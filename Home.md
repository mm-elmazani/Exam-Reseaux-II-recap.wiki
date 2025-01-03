# Etape de configuration exam Réseaux II basé sur la vidéo suiavnte (https://www.youtube.com/watch?v=di1psAdw5Ok)



### Config les serveurs :
config  dans **Desktop** :
- ipv4
- subnet Mask 
- Default Gateway (adresse du switch L3 ou du routeur, sa dépend du réseaux)
- DNS server


### Config les hostnames des switch et switch layer3 et routeur 
``` 
conf t
hostname <nom de du device> 
```

### Définir les vlans sur les switchs (l2 et l3)
exemple :
```DEVICE#conf t 
DEVICE(config)# vlan 10
DEVICE(config-vlan)# name Prod
DEVICE(config-vlan)# ex //pour 'exit' 
```  


### DANS SWITCH:  
associer les vlan au int physique (avec switch mode access) et faire le trunk entre le switch et soit le swicth l3 ou routeur.

exemple : 
```
DEVICE(config)# int f0/1
DEVICE(config-if)# switchport mode access 
DEVICE(config-if)# switchport access vlan 90
DEVICE(config-if)# ex
///////////// trunk part. /////////////
DEVICE(config)# int g0/1
DEVICE(config-if)# switch mode trunk
```
si le switch n'est pas modele 2960 (voir à 7:30), il faut ajouter :
``` switchport trunk encapsulation dot1q ```


### Mettre no shut dans le routeurs. Dans vidéo de benja, il a no shut le int G0/1 du routeur pour enregistrer les config du mode trunk du switch DMZ-SW-01 (Voir à 9:00 ).
commande importante à la fin de cette étape :
apres avoir fait 'mode trunk' entre le **switch** et le **routeur**, il faut préciser les vlans en mode trunk avec la commande suivante :
``` switchport trunk allowed vlan 1,90,100 ``` 

### config le switch l3 
(il se config comme un routeur + mettre 'ip routing', pour activer l'inter vlan + 'ip helper-adress `ip de du serv dhcp` ', pour config le DHCP des machines de PROD-01 et IT-01 vue que celui-ci est dans un autre réseaux + 'no switchport') (VOIR à 10:36 ou screenshot).

exemple :
```
S1-CSW-01(config)# int vlan 10
S1-CSW-01(config-if)# ip add 10.29.10.254 255.255.255.0
S1-CSW-01(config-if)# no shut
S1-CSW-01(config-if)# ex

S1-CSW-01(config)# int vlan 90
S1-CSW-01(config-if)# ip add 10.29.90.254 255.255.255.0
S1-CSW-01(config-if)# no shut
S1-CSW-01(config-if)# ex

S1-CSW-01(config)# int vlan 100
S1-CSW-01(config-if)# ip add 10.29.100.254 255.255.255.0
S1-CSW-01(config-if)# no shut
S1-CSW-01(config-if)# ex

S1-CSW-01(config)# ip routing //pour activer le routage 

S1-CSW-01(config)# int vlan 10
S1-CSW-01(config-if)# ip helper-address 10.29.90.11 //adresse du serveur dhcp pour que 
les machines qui reçoit leur adresses IP de manière dynamique
S1-CSW-01(config-if)# ex
S1-CSW-01(config)# int vlan 100
S1-CSW-01(config-if)# ip helper-address 10.29.90.11 
S1-CSW-01(config-if)# ex

S1-CSW-01(config)# int g1/0/24 //connexion avec le routeur
S1-CSW-01(config-if)# no switchport
S1-CSW-01(config-if)# ip add 10.29.0.253 255.255.255.240 //.240 pour le masque car '/29'
S1-CSW-01(config-if)# no shut
S1-CSW-01(config-if)# ex


```

### config le routeur 
long à expliquer voir 14:16 et config OSPF (ou rip sa dépend de ce qui est demandé à l'exam)

```
S1-RT-01(config)# int g0/0
S1-RT-01(config-if)# ip add 10.29.0.254 255.255.255.248
S1-RT-01(config-if)# no shut
S1-RT-01(config-if)# ex

S1-RT-01(config)# int g0/0/0 // config pour se connecter avec l'ISP
S1-RT-01(config-if)# ip add 200.0.0.100 255.255.255.0
S1-RT-01(config-if)# no shut
S1-RT-01(config-if)# ex

S1-RT-01(config)# int g0/1.1 //config les sous-adresse
S1-RT-01(config-subif)# encapsulation dot1Q 1
S1-RT-01(config-subif)# ip add 172.29.1.254 255.255.255.0
S1-RT-01(config-subif)# no shut
S1-RT-01(config-subif)# ex 

S1-RT-01(config)# int g0/1.90
S1-RT-01(config-subif)# encapsulation dot1Q 90
S1-RT-01(config-subif)# ip add 172.29.90.254 255.255.255.0
S1-RT-01(config-subif)# no shut
S1-RT-01(config-subif)# ex

S1-RT-01(config)# int g0/1.100
S1-RT-01(config-subif)# encapsulation dot1Q 100
S1-RT-01(config-subif)# ip add 172.29.100.254 255.255.255.0
S1-RT-01(config-subif)# no shut
S1-RT-01(config-subif)# ex

///////////// OSPF part. /////////////

S1-RT-01(config)# router ospf 1
S1-RT-01(config-router)# network 10.29.0.248 0.0.0.7 area 0
S1-RT-01(config-router)# network 172.29.90.0 0.0.0.255 area 0
S1-RT-01(config-router)# network 172.100.90.0 0.0.0.255 area 0
S1-RT-01(config-router)# passive-interface g0/1.1
S1-RT-01(config-router)# passive-interface g0/1.90
S1-RT-01(config-router)# passive-interface g0/1.100

S1-RT-01(config-router)# default-information originate //ce routeur est 
le plus proche d'internet, d'ISP
S1-RT-01(config-router)# ex
S1-RT-01(config)# ip route 0.0.0.0 0.0.0.0 200.0.0.254

```




### config Switch L3 le OSPF

```
S1-CSW-01(config)# routet OSPF 1
S1-CSW-01(config-router)# network 10.29.0.248 0.0.0.7 area 0
S1-CSW-01(config-router)# network 10.29.10.0 0.0.0.255 area 0
S1-CSW-01(config-router)# network 10.29.100.0 0.0.0.255 area 0
S1-CSW-01(config-router)# network 10.29.90.0 0.0.0.255 area 0
S1-CSW-01(config-router)# network 10.29.1.0 0.0.0.255 area 0
S1-CSW-01(config-router)# passive-interface vlan 10
S1-CSW-01(config-router)# passive-interface vlan 100
S1-CSW-01(config-router)# passive-interface vlan 90

```



### Config SERV DHCP et Config le DNS
Mettre en 'ON' et créer les serveurPool

**S1-SRV-01** (DHCP, DNS, WWW)
- Dans Services
    - DHCP
        - Service : **ON**
        - Pool Name :  POOL_VLAN_10
        - Default Gateway : 10.29.10.254
        - DNS : 10.29.90.11
        - Start IP Address : 10 29 **10** **1**
        - Subnet Mask : 255 255 255 0
        - Maximum Number of Users : 200
        - **Add**

        - Pool Name :  POOL_VLAN_100
        - Default Gateway : 10.29.100.254
        - DNS : 10.29.90.11
        - Start IP Address : 10 29 **100** **1**
        - Subnet Mask : 255 255 255 0
        - Maximum Number of Users : 200
        - **Add**

    - DNS
        - DNS Service : **ON**
        - Resource Records : Name : **www.formation.lab** Type : **A Record** 
        - Adress : 172.29.90.10
        - **Add**
        - Resource Records : Name : **www.intranet.formation.lab** Type : **A Record** 
        - Adress : 10.29.90.11
        - **Add**
        - Resource Records : Name : **www.isp.lab** Type : **A Record** 
        - Adress : 1.1.1.1
        - **Add**


### Config le serv DNS coté ISP 
Mettre en 'ON' etc.

- Dans Services
    - DNS
        - DNS Service : **ON**
        - Resource Records : Name : **www.formation.lab** Type : **A Record** 
        - Adress : 172.29.90.10
        - **Add**
        




### Activer le DHCP dans les pc 
essayer d'activer 2x (en reppassant à STATIC), car la 1er fois, Forte chance que sa met les mauvaises adresses (voir à 23:42)
- Dans Prod-01
    - Dans Desktop
        - IP Configuration
            - IP Configuration
                - **DHCP**

- Dans IT-01
    - Dans Desktop
        - IP Configuration
            - IP Configuration
                - **DHCP**

### Config la NAT dans le routeur (nat inside et outside)

``` 
S1-RT-01(config)# int g0/0
S1-RT-01(config-if)# ip nat inside
S1-RT-01(config-if)# ex
S1-RT-01(config)# int g0/0/0
S1-RT-01(config-if)# ip nat outside
S1-RT-01(config-if)# ex
S1-RT-01(config)# int g0/1.1
S1-RT-01(config-if)# ip nat inside
S1-RT-01(config-if)# ex
S1-RT-01(config)# int g0/1.90
S1-RT-01(config-if)# ip nat inside
S1-RT-01(config-if)# ex
S1-RT-01(config)# int g0/1.100
S1-RT-01(config-if)# ip nat inside
S1-RT-01(config-if)# ex
S1-RT-01(config)# access-list 1 permit 10.29.0.0 0.0.255.255 //basé sur le réseaux générale  10.29.0.0/16
S1-RT-01(config)# access-list 1 permit 179.29.0.0 0.0.255.255 //basé sur le résaux générale  172.29.0.0/16
S1-RT-01(config)# ip nat inside source list 1 interface g0/0/0 overload
S1-RT-01(config)# ip nat inside source static tcp 172.29.90.10 80 200.0.0.100 80
```
### Config les MDP et SSH

dans switch 1
```
S1-SW-01(config)# int vlan 100 
S1-SW-01(config-if)# ip add 10.29.100.241 255.255.255.0
S1-SW-01(config-if)# no shut
S1-SW-01(config-if)# ex
S1-SW-01(config)# ip default gateway 10.29.100.254
```
dans switch 2

```
S1-SW-02(config)# int vlan 100 
S1-SW-02(config-if)# ip add 10.29.100.241 255.255.255.0
S1-SW-02(config-if)# no shut
S1-SW-02(config-if)# ex
S1-SW-02(config)# ip default gateway 10.29.100.254
```
dans switch DMZ

```
DMZ-SW-01(config)# int vlan 100 
DMZ-SW-01(config-if)# ip add 172.29.100.241 255.255.255.0
DMZ-SW-01(config-if)# no shut
DMZ-SW-01(config-if)# ex
DMZ-SW-01(config)# ip default gateway 172.29.100.254
```
RE dans switch 1
```
S1-SW-01(config)# ip domain-name formation.lab 
S1-SW-01(config)# crypto key generate rsa 
How many bits in the module [512]: 1024
S1-SW-01(config)# username admin secret cisco
S1-SW-01(config)# line console 0 
S1-SW-01(config-line)# password cisco
S1-SW-01(config-line)# login
S1-SW-01(config-line)# ex
S1-SW-01(config)# ip access-list standart permit_it
S1-SW-01(config-std-nacl)# permit 10.29.100.0 0.0.0.255
S1-SW-01(config-std-nacl)# permit 172.29.100.0 0.0.0.255
S1-SW-01(config-std-nacl)# ex
S1-SW-01(config)# line vty 0 15 // 0 à 15 sur les switch
S1-SW-01(config-line)# transport input ssh
S1-SW-01(config-line)# login local
S1-SW-01(config-line)# access-class permit_it in 
S1-SW-01(config-line)# ex
S1-SW-01(config)# ip ssh version 2
```
RE Dans switch 2
```
S1-SW-02(config)# ip domain-name formation.lab 
S1-SW-02(config)# crypto key generate rsa 
How many bits in the module [512]: 1024
S1-SW-02(config)# username admin secret cisco
S1-SW-02(config)# line console 0 
S1-SW-02(config-line)# password cisco
S1-SW-02(config-line)# login
S1-SW-02(config-line)# ex
S1-SW-02(config)# ip access-list standart permit_it
S1-SW-02(config-std-nacl)# permit 10.29.100.0 0.0.0.255
S1-SW-02(config-std-nacl)# permit 172.29.100.0 0.0.0.255
S1-SW-02(config-std-nacl)# ex
S1-SW-02(config)# line vty 0 15 // 0 à 15 sur les switch
S1-SW-02(config-line)# transport input ssh
S1-SW-02(config-line)# login local
S1-SW-02(config-line)# access-class permit_it in 
S1-SW-02(config-line)# ex
S1-SW-02(config)# ip ssh version 2
```

RE dans switch DMZ
```
DMZ-SW-01(config)# ip domain-name formation.lab 
DMZ-SW-01(config)# crypto key generate rsa 
How many bits in the module [512]: 1024
DMZ-SW-01(config)# username admin secret cisco
DMZ-SW-01(config)# line console 0 
DMZ-SW-01(config-line)# password cisco
DMZ-SW-01(config-line)# login
DMZ-SW-01(config-line)# ex
DMZ-SW-01(config)# ip access-list standart permit_it
DMZ-SW-01(config-std-nacl)# permit 10.29.100.0 0.0.0.255
DMZ-SW-01(config-std-nacl)# permit 172.29.100.0 0.0.0.255
DMZ-SW-01(config-std-nacl)# ex
DMZ-SW-01(config)# line vty 0 15 // 0 à 15 sur les switch
DMZ-SW-01(config-line)# transport input ssh
DMZ-SW-01(config-line)# login local
DMZ-SW-01(config-line)# access-class permit_it in 
DMZ-SW-01(config-line)# ex
DMZ-SW-01(config)# ip ssh version 2

```

Dans routeur
```
S1-RT-01(config)# ip domain-name formation.lab 
S1-RT-01(config)# crypto key generate rsa 
How many bits in the module [512]: 1024
S1-RT-01(config)# username admin secret cisco
S1-RT-01(config)# line console 0 
S1-RT-01(config-line)# password cisco
S1-RT-01(config-line)# login
S1-RT-01(config-line)# ex
S1-RT-01(config)# ip access-list standart permit_it
S1-RT-01(config-std-nacl)# permit 10.29.100.0 0.0.0.255
S1-RT-01(config-std-nacl)# permit 172.29.100.0 0.0.0.255
S1-RT-01(config-std-nacl)# ex
S1-RT-01(config)# line vty 0 4 // 0 à 4 sur les routeurs
S1-RT-01(config-line)# transport input ssh
S1-RT-01(config-line)# login local
S1-RT-01(config-line)# access-class permit_it in 
S1-RT-01(config-line)# ex
S1-RT-01(config)# ip ssh version 2
```

Dans Switch L3
```
S1-CSW-01(config)# ip domain-name formation.lab 
S1-CSW-01(config)# crypto key generate rsa 
How many bits in the module [512]: 1024
S1-CSW-01(config)# username admin secret cisco
S1-CSW-01(config)# line console 0 
S1-CSW-01(config-line)# password cisco
S1-CSW-01(config-line)# login
S1-CSW-01(config-line)# ex
S1-CSW-01(config)# ip access-list standart permit_it
S1-CSW-01(config-std-nacl)# permit 10.29.100.0 0.0.0.255
S1-CSW-01(config-std-nacl)# permit 172.29.100.0 0.0.0.255
S1-CSW-01(config-std-nacl)# ex
S1-CSW-01(config)# line vty 0 4 // 0 à 4 sur les routeurs
S1-CSW-01(config-line)# transport input ssh
S1-CSW-01(config-line)# login local
S1-CSW-01(config-line)# access-class permit_it in 
S1-CSW-01(config-line)# ex
S1-CSW-01(config)# ip ssh version 2
```