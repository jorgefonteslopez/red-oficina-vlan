# Red de una oficina con VLAN

Red de una oficina pequeña hecha con Cisco Packet Tracer. Separa usuarios, impresión, servidores e invitados en VLAN distintas. Usa un router 2911 y 3 switches 2960, con enlaces dobles entre los switches.

**Tecnologías:** VLAN, EtherChannel, DHCP, DNS, NAT, ACL, SSH y wifi con WPA2-PSK

**Estado:** red terminada y probada.

**Para abrirla:** descarga `red-oficina.pkt` y ábrelo con Cisco Packet Tracer 9.

**Configuración de cada equipo:** [Router](configuraciones/Router.txt), [SW1](configuraciones/SW1.txt), [SW2](configuraciones/SW2.txt) y [SW3](configuraciones/SW3.txt), con la contraseña oculta.

## Diseño y montaje

![Diseño de la red](capturas/1-Diseño-red.png)

## Redes

| VLAN | Nombre | Red | Equipos |
|---|---|---|---|
| 10 | Usuarios | 192.168.10.0/24 | PC0, PC1, PC2 |
| 20 | Impresión | 192.168.20.0/24 | PC3, impresora |
| 30 | Servidores | 192.168.30.0/24 | WEB, DNS, DHCP |
| 40 | Wifi de invitados | 192.168.40.0/24 | AP, invitado |
| 99 | Nativa | Sin IP | Troncales |

PC3 está en la VLAN 20 para probar el DHCP y los permisos desde una red distinta a la de los usuarios.

## IP fijas

| Equipo | IP | Puerta de enlace |
|---|---|---|
| WEB | 192.168.30.10 | 192.168.30.1 |
| DHCP | 192.168.30.20 | 192.168.30.1 |
| DNS | 192.168.30.30 | 192.168.30.1 |
| Impresora | 192.168.20.20 | 192.168.20.1 |
| Servidor de Internet (Server3) | 203.0.113.10 | Sin puerta de enlace |

Los PC y el portátil usan DHCP.

## Puertos

| Conexión | Puertos |
|---|---|
| PC0, PC1, PC2 | SW1 Fa0/1-3 |
| WEB | SW1 Fa0/4 |
| AP | SW1 Fa0/7 |
| Router G0/0 | SW1 G0/1 |
| Router G0/1 | Módem, hacia Internet |
| PC3, impresora | SW2 Fa0/1-2 |
| DNS, DHCP | SW3 Fa0/1-2 |
| SW1, SW2 | Fa0/5-6 |
| SW2, SW3 | Fa0/10-11 |
| SW1, SW3 | Fa0/15-16 |

## Switches

- **EtherChannel (LACP):** cada enlace doble funciona como uno solo. Si se corta un cable, sigue el otro.
- **STP (Rapid PVST):** SW1 es el puente raíz y SW2 queda de reserva. El enlace entre SW2 y SW3 está bloqueado para que no haya bucles, y entra si falla otro.
- **Troncales:** dejan pasar todas las VLAN, con la 99 como nativa.

![VLAN, EtherChannel y troncales en SW1](capturas/2-SW1-vlan.png)

Capturas de los otros dos: [SW2](capturas/2-SW2-vlan.png) y [SW3](capturas/2-SW3-vlan.png).

## Router

Tiene una subinterfaz por VLAN, que hace de puerta de enlace. Con `ip helper-address` lleva las peticiones DHCP al servidor, que está en otra VLAN.

![Router](capturas/3-router.png)

## Servidor DHCP

Reparte las IP de las VLAN 10, 20 y 40, a partir de la `.100` de cada red. En la captura, PC0 recibe la suya de un servidor que está en la VLAN 30.

![DHCP](capturas/4-DHCP.png)

## DNS y web

He creado dos webs de ejemplo para demostrar la conexión entre los PC y los servidores. El servidor DNS permite abrirlas por su nombre: `www.oficina.local`, la de la oficina, y `www.exterior.com`, la de fuera.

![Web](capturas/5.web.png)

## NAT

Toda la oficina sale a Internet con la IP del router, `203.0.113.1`. El servidor de fuera no tiene puerta de enlace, así que sin NAT no puede responder a los PC.

![Traducción NAT en el router](capturas/6-nat.png)

![Web de fuera abierta desde PC0](capturas/6-web-exterior.png)

## Wifi de invitados

La red se llama `Invitados` y usa WPA2-PSK.

![La wifi Invitados con WPA2-PSK, vista desde el portátil](capturas/7-wifi.png)

Los invitados salen a Internet, pero no llegan a los equipos de la oficina. De la red interna solo pueden usar el DHCP y el DNS. Lo controla la ACL `INVITADOS`, puesta en la VLAN 40.

![Reglas de la ACL INVITADOS en el router](capturas/7-acl.png)

![El invitado no llega a PC0, pero sí a Internet](capturas/7-invitados.png)

## Prueba de fallo

Dejé un `ping` continuo de PC0 al servidor DNS y apagué los dos cables entre SW1 y SW3:

- **Cae un cable:** el `ping` sigue, porque EtherChannel usa el otro.
- **Caen los dos:** se corta y vuelve solo. STP activa el camino por SW2, que estaba en espera.

Con el STP de fábrica (PVST) se perdieron 5 `ping`:

![Corte con PVST: 5 ping perdidos](capturas/8-redundancia.png)

Cambié los tres switches a Rapid PVST y repetí la prueba. Se perdieron 2:

![Corte con Rapid PVST: 2 ping perdidos](capturas/8-redundancia-rapida.png)

## Seguridad

- Los puertos sin usar de los switches están apagados.
- El router se administra por SSH, solo desde la VLAN 10.

![Acceso al router por SSH desde PC0](capturas/9-ssh.png)

## Problemas que tuve

| Problema | Causa | Solución |
|---|---|---|
| El cable no entraba en Cloud-PT | Solo tiene un puerto Ethernet; los demás son serie, teléfono y coaxial | Puse un módem de cable entre el router y la nube |
| La troncal entre SW1 y SW3 no dejaba pasar las VLAN | Al configurarla permití solo la VLAN 99 | Se ve con `show interfaces trunk`; lo arreglé con `switchport trunk allowed vlan all` |
| PC0, PC1, PC2 e Invitado tenían una IP APIPA (`169.254.x.x`) | No había renovado la IP de cada equipo después de configurar el servidor | Ejecuté `ipconfig /release` y `ipconfig /renew` para que el DHCP recibiese la petición y completase el proceso DORA (Discover, Offer, Request, Acknowledge) |
| El Invitado podía llegar a la oficina | A la ACL le faltaban las líneas `deny`, y el `permit ip any any` lo dejaba pasar todo | La borré y la creé otra vez en orden, porque el router aplica la primera línea que coincide |
| El SSH rechazaba la contraseña | En las líneas `vty` estaba `login`, que no mira los usuarios creados en el router | Lo vi con `show running-config` y lo cambié por `login local` |

## Lo que mejoraría

Todo pasa por SW1: si se apaga, la oficina se queda sin router y sin Internet. Esta red es una práctica; en una real pondría otro switch por si cae, con un segundo router conectado a él.

## Qué aprendí

- La diferencia entre `login` y `login local` en un router: el primero pide la contraseña de la línea y el segundo usa los usuarios creados en el equipo.
- A razonar mejor el diseño de una red, por ejemplo qué pasa si cae SW1.
- A documentar un proyecto en un README para que otra persona lo entienda.
