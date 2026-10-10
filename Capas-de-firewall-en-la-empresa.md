# Capas de cortafuegos en la empresa

El tráfico hasta un servidor de la oficina no lo filtra un solo aparato. Pasa por un cortafuegos de perímetro, entra en un segmento de red separado del resto por VLAN, y todavía tiene que convencer al cortafuegos del propio servidor. Cada capa decide una cosa distinta, la gestiona gente distinta y, cuando algo no llega, el diagnóstico consiste en saber en cuál se ha quedado. Esta guía reparte esas decisiones.

## Las capas

```mermaid
flowchart LR
  NET["Internet"]
  PER["Cortafuegos de perímetro"]
  SEG["Segmento de la VLAN"]
  HOST["Cortafuegos del host"]
  SRV["Servicio"]
  NET --> PER
  PER --> SEG
  SEG --> HOST
  HOST --> SRV
```

**El perímetro decide qué puede entrar desde fuera.** Es un equipo dedicado, o un security group en la nube, entre la red de la organización e Internet. Sus reglas hablan de redes y de servicios: el correo entra, la web entra, el escritorio remoto no entra desde cualquier sitio, y el resto se queda fuera. Lo suele llevar quien lleva la red. Un puerto cerrado aquí hace que el servidor ni siquiera vea el intento: en el servidor no hay nada que mirar, ni en sus logs ni en su cortafuegos, porque el paquete no llegó.

**La VLAN decide quién está en la misma red.** Dentro de la oficina, puestos, servidores, invitados y gestión no comparten tráfico aunque cuelguen del mismo switch. Cada grupo va en una VLAN con su subred, y para pasar de una a otra el tráfico tiene que cruzar un router o un switch de capa 3, que es donde se puede filtrar otra vez: los puestos llegan a los servidores de ficheros por el puerto que toca, y no llegan a la red de gestión. Esta capa es la que contiene un problema cuando un puesto se compromete: el salto a los servidores tiene que cruzar un sitio donde hay reglas, en lugar de ser un paquete más dentro de la misma red.

**El cortafuegos del host decide qué acepta esa máquina concreta.** Aunque el perímetro y la VLAN dejen pasar un puerto, el servidor puede rechazarlo. Es la última capa y la que sobrevive cuando las otras fallan o cuando el ataque viene de dentro del propio segmento. En Linux lo gestionan firewalld, nftables o ufw, uno solo; en Windows, el cortafuegos con sus perfiles de dominio, privado y público. Lo lleva quien administra el servidor, y la regla de oro es la misma en los dos: se acepta lo del rol y se descarta el resto.

Las tres capas repiten reglas a propósito. Que el perímetro permita el 443 y el servidor también lo permita no es redundancia inútil: es que cada capa sigue haciendo su trabajo el día que otra se configura mal.

## Dónde se corta

Para localizar la capa se prueba desde sitios distintos, no se abre nada «para probar».

| Prueba | Si funciona desde dentro del segmento y no desde fuera | Si no funciona ni desde el mismo segmento |
|--------|----------------------------------------------------------|--------------------------------------------|
| Llegar al puerto del servicio | El perímetro, o el filtrado entre VLAN, lo está parando. El servidor está bien. | El servidor no escucha, o su cortafuegos lo rechaza. El perímetro ni entra en la conversación. |
| Llegar a la IP pero no al puerto | Hay una regla de puerto, no de red. | El servicio no está arrancado, o el puerto está cerrado en el host. |
| No llegar ni a la IP | Ruta o VLAN: el origen y el destino no tienen camino. | Igual, más cerca: interfaz, VLAN del puerto o puerta de enlace. |

La comprobación de dentro es un equipo de la misma VLAN que el servidor. La de fuera es uno de otra VLAN, o de Internet si el servicio es público. `Test-NetConnection` en Windows y `nc` o `curl` en Linux dicen si el puerto abre; `ss -tulpn` en el servidor dice si hay alguien escuchando. Si nadie escucha, ninguna regla de cortafuegos del mundo va a hacer que responda.

## Qué se decide en cada capa

| Decisión | Capa | Chuleta |
|----------|------|---------|
| ¿Este servicio se publica en Internet? | Perímetro | [NAT y enrutado](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/nat-enrutado.md) |
| ¿Qué grupos de equipos se ven entre sí? | VLAN y el filtrado entre ellas | [VLAN y conmutación](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/vlan-switching.md) |
| ¿Qué acepta este Linux? | Cortafuegos del host | [Cortafuegos en Linux](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/firewall-linux.md) |
| ¿Qué acepta este Windows? | Cortafuegos del host | [Firewall y acceso en Windows](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/windows-firewall-acceso.md) |
| La gente de fuera de la oficina, ¿cómo entra? | VPN, que deja a la persona en un segmento concreto | [VPN](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/vpn-conceptos.md) |

## Chuletas relacionadas

- [Diagnóstico](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/diagnostico.md)
- [Direccionamiento](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/direccionamiento.md)
- [Dónde mira un admin cuando algo falla](Donde-mira-un-admin-cuando-algo-falla)

[← Home](Home)
