# Mapa de protocolos

Dónde vive cada familia de protocolos dentro de las siete capas OSI. Sirve para situar un nombre la primera vez que aparece: HTTP es aplicación, TCP es transporte, OSPF es red, Ethernet es enlace. La lista completa, con búsqueda y el grafo de cada familia, está en el repositorio: [mapa de protocolos](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/mapa-protocolos/README.md). Aquí va el hilo, no las doscientas casillas.

> [!NOTE]
> El modelo OSI es un mapa, no una foto de lo que hay en el cable. TCP/IP junta presentación y sesión dentro de la aplicación, y trata el enlace y la física como una sola capa de acceso. Aun así, las siete capas sirven para decir en qué sitio se rompe algo.

## Las capas

```mermaid
flowchart TB
  APP["7 Aplicación"]
  PRES["6 Presentación"]
  SESS["5 Sesión"]
  TRANS["4 Transporte"]
  NET["3 Red"]
  LINK["2 Enlace"]
  PHY["1 Física"]
  APP --> PRES
  PRES --> SESS
  SESS --> TRANS
  TRANS --> NET
  NET --> LINK
  LINK --> PHY
```

**Aplicación.** Es lo que el usuario reconoce: una web, un correo, un nombre, una carpeta compartida. HTTP, DNS, SMTP, SSH, LDAP y SMB viven aquí. Cuando el puerto abre y la respuesta es un código de error, el fallo es de esta capa, no de la red.

**Presentación.** Cómo se representan los datos para que dos sistemas se entiendan, y el cifrado del canal. TLS se suele contar aquí, aunque en la práctica vaya pegado a la aplicación. Un certificado que no coincide es un problema de esta capa: el paquete ha llegado.

**Sesión.** Abrir y mantener el diálogo. En TCP/IP casi no se ve como protocolo aparte; en otras familias (NetBIOS, SIP, iSCSI) la sesión es explícita. Si la conexión se establece y a medio trabajo se cae sin un error de red, mira aquí.

**Transporte.** Llevar los datos de un programa a otro. TCP garantiza orden y entrega. UDP no garantiza nada y por eso lo usan DNS, voz y QUIC. QUIC, que es el transporte de HTTP/3, va sobre UDP: cerrar solo el TCP 443 no cierra el HTTPS moderno. La chuleta de [HTTP](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/http.md) lo desarrolla.

**Red.** Elegir el camino entre redes. IPv4, IPv6 e ICMP viven aquí, y también quien anuncia las rutas: RIP en redes pequeñas, OSPF dentro de una organización, BGP entre organizaciones. La chuleta de [enrutamiento dinámico](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/enrutamiento-dinamico.md) dice qué mirar cuando una red deja de ser alcanzable. La de [NAT y enrutado](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/nat-enrutado.md) explica la tabla de rutas que esos protocolos rellenan.

**Enlace.** Entregar una trama al vecino del mismo cable o del mismo Wi-Fi. Ethernet, PPP y las VLAN. Si dos equipos de la misma subred no se ven, el problema está aquí o en la física, no en BGP.

**Física.** La señal: cobre, fibra o radio. No hay direcciones. Un enlace que no se levanta, una fibra cruzada o una radio sin cobertura se quedan en esta capa y no llegan a tener IP.

## Familias

Cada familia es una pila completa, no un protocolo suelto. TCP/IP es la que verás casi siempre. Las demás explican nombres que salen en redes concretas o en documentación vieja.

| Familia | Qué agrupa |
|---------|------------|
| TCP/IP | La pila de Internet, de HTTP hasta Ethernet. |
| UNIX | NFS, NIS y RPC sobre IP. |
| Novell | NetWare: directorio, NCP, SPX e IPX. |
| Microsoft | Active Directory, SMB, Kerberos y LDAP. |
| SAN | Almacenamiento en red: Fibre Channel e iSCSI. |
| IBM | SNA y APPC, de sistemas históricos. |
| ISO | Los protocolos del propio modelo OSI, distintos de TCP/IP. |
| VoIP | Señalización y transporte de voz y vídeo. |
| VPN y seguridad | TLS, SSH, IPsec, WireGuard y el control de acceso a la red. |
| Apple | AppleTalk y servicios de red de Apple, en su mayoría históricos. |

## Chuletas relacionadas

- [Modelo y puertos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/modelo-puertos.md)
- [DNS](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/dns.md)
- [HTTP](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/http.md)
- [TLS](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/tls.md)
- [DHCP y DNS en Windows Server](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/dhcp-dns-windows-server.md)
- [VLAN](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/vlan-switching.md)
- [VPN](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/vpn-conceptos.md)
- [Samba y NFS](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/compartir-samba-nfs.md)
- [Active Directory](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/active-directory.md)

[← Home](Home)
