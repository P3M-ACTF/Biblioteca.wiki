# Camino de un paquete

Secuencia típica cuando un cliente pide un recurso por nombre: resolución DNS, salida por la red (enrutado/NAT) y conversación HTTP.

> [!NOTE]
> Diagrama orientativo de diagnóstico. Los caminos reales pueden incluir VPN, proxies o balanceadores.

## Secuencia

```mermaid
sequenceDiagram
  participant C as Cliente
  participant D as DNS
  participant R as Router / NAT
  participant S as Servidor HTTP

  C->>D: Consulta A/AAAA del nombre
  D-->>C: Dirección IP
  C->>R: Paquete hacia IP:443/80
  Note over R: Enrutado y, si aplica, SNAT/masquerade
  R->>S: Tráfico hacia el servicio
  S-->>R: Respuesta HTTP/TLS
  R-->>C: Respuesta al cliente
```

## Qué ocurre en cada paso

**El cliente pregunta el nombre.** La aplicación no sabe la dirección del servidor: sabe el nombre. Pregunta a su resolver DNS, que casi siempre es el de la red (en un dominio, un controlador). La respuesta es una o varias direcciones, y llega con un tiempo de validez. Si este paso falla, da igual lo bien que esté el resto: no hay adónde enviar el paquete. Un nombre interno que resuelve en la oficina y no en casa suele ser un DNS público configurado donde tocaba el del dominio.

**El cliente elige por dónde sacar el paquete.** Con la dirección ya conocida, mira su tabla de rutas. Si el destino está en su propia red, lo envía directo; si no, se lo entrega a su puerta de enlace. El router repite la decisión salto a salto. Cuando el destino es una dirección privada vista desde fuera, aquí entra el NAT: el router reescribe el origen para que la respuesta tenga cómo volver. Si hay ruta y no hay respuesta, el corte suele estar en esa traducción o en un cortafuegos del camino, no en el nombre.

**El servidor responde a la petición.** Con el transporte ya establecido (y TLS negociado, si es HTTPS), el cliente envía la petición HTTP y el servidor contesta con un código. Llegar aquí significa que el nombre, la ruta y el puerto funcionan: un 401, un 404 o un 502 son problemas del servicio, no de la red. Un 502 en concreto suele decir que el servidor al que llamaste está bien y el de detrás no.

## Lectura por capas

| Etapa | Si falla aquí… |
|-------|----------------|
| **DNS** | Nombre no resuelve o resuelve mal → mirar resolver, registros, caché |
| **Enrutado / NAT** | Hay IP pero no hay camino → rutas, gateway, NAT de salida o DNAT |
| **HTTP** | Hay TCP/TLS pero la app responde mal → métodos, códigos, cabeceras, upstream |

## Orden de depuración sugerido

El orden es el del propio camino, porque cada paso depende del anterior. Saltarse el DNS y ponerse a mirar el servidor es la forma habitual de perder una hora.

1. ¿Resuelve el nombre, y a la dirección que crees? `dig` contra el DNS que usa el equipo, y otra vez contra un DNS público si quieres saber si el nombre es interno.
2. ¿Hay ruta hasta esa dirección? `ip route get` dice por dónde saldría. Un ping a la puerta de enlace y otro a la IP de destino separan «no llego a mi router» de «no llego al servidor».
3. ¿El servicio responde? `curl -v` enseña si el TCP conecta, si TLS valida y qué código HTTP vuelve. El punto donde se corta es el diagnóstico.

## Chuletas relacionadas

- [DNS](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/dns.md)
- [NAT y enrutado](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/nat-enrutado.md)
- [HTTP](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/http.md)
- [Diagnóstico](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/diagnostico.md)

[← Home](Home)
