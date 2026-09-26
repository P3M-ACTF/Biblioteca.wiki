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

## Lectura por capas

| Etapa | Si falla aquí… |
|-------|----------------|
| **DNS** | Nombre no resuelve o resuelve mal → mirar resolver, registros, caché |
| **Enrutado / NAT** | Hay IP pero no hay camino → rutas, gateway, NAT de salida o DNAT |
| **HTTP** | Hay TCP/TLS pero la app responde mal → métodos, códigos, cabeceras, upstream |

## Orden de depuración sugerido

1. ¿Resuelve el nombre? (`dig` / `resolvectl`)  
2. ¿Hay ruta y gateway? (`ip route`, ping acotado)  
3. ¿El servicio responde? (`curl -v`, códigos HTTP)

## Chuletas relacionadas

- [DNS](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/dns.md)
- [NAT y enrutado](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/nat-enrutado.md)
- [HTTP](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/http.md)
- [Diagnóstico](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/diagnostico.md)

[← Home](Home)
