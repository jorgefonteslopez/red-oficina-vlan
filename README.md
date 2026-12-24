# red-oficina-vlan
Red de una oficina pequeña hecha con Cisco Packet Tracer. Separa Usuarios, impresion, servidores en VLANs edstinadas, con 3 switches unidos por enlaces dobles
**Tecnologías:** VLAN, EthernetChanel, DHCP, DNS, NAT, Internet WPA2.PSK
**Estado:** Montaje hecho, falte configurar sw, routers, IPs, servidores

## Diseño y montaje
![Diseño de la red](capturas/1-Diseño-red.png)
## Redes
Clasificados como:
|---|---|---|---|
| VLAN | Nombre | Red | Equipos |
|  10  |    |  192.168.10.0/24  |  PC0, PC1, PC2  |
|  20  |    |  192.168.20.0/24  |  PC3, impresora  |
|  30  |    |  192.168.30.0/24  |  WEB, DNS, DHCP  |
|  40  |    |  192.168.40.0/24  |  AP, invitado  |
|  99  |    |  sin IP  |  Troncales entre switches  |

## Puertos
Divididos por: 
|---|---|
|  Conexion  |  Puertos  |
|  PC0, PC1, PC2  |  SW1 Fa0/1-3  |
|  WEB  |  Fa0/4  |
|  AP  |  SW1 Fa0/7  |
|  Router G0/0  |  SW1 G0/0  |
|  PC3, impresora  |  Fa0/1-2  |
|  DNS, DHCP  |  SW3 Fa0/1-2  |
|  SW1, SW2  |  Fa0/5-6  |
|  SW2, SW3  |  Fa0/10-11  |
|  SW1, SW3  |  Fa0/15-16  |
## Problemas que tuve
|---|---|---|
|  El cable no entraba en Cloud-PT  |  Solo tiene un puerto ethernet, lo demas eran en serie, telefono y coaxial  |  Puse modem de cable entre el router y la nube y ya va  |