# Cadena de confianza TLS

Cómo se relacionan certificado hoja, intermedias, CA raíz y el handshake. Complementa la chuleta TLS (comandos y campos).

## Esquema

```mermaid
flowchart LR
  C[Cliente]
  S[Servidor]
  V{¿Cadena ancla en raíz de confianza?}
  K[Claves de sesión / AEAD]
  X[Error: untrusted / incomplete chain]
  A[Tráfico de aplicación cifrado]
  C -->|ClientHello + SNI| S
  S -->|ServerHello + Certificate| C
  C --> V
  V -->|Sí| K
  V -->|No| X
  K --> A
```

```mermaid
flowchart TB
  LEAF["Certificado hoja<br>SAN = hostname"]
  INT["Intermedia(s)"]
  ROOT["CA raíz<br>almacén del cliente"]
  LEAF -->|firmado por| INT
  INT -->|firmado por| ROOT
```

## Piezas

| Pieza | Rol |
|-------|-----|
| **Hoja (leaf)** | Identifica el servidor (SAN); clave privada solo en el servidor |
| **Intermedia** | Encadena hasta la raíz; debe enviarse en el handshake |
| **Raíz** | Ancla de confianza preinstalada (o corporativa) |
| **Handshake** | Negocia versión/ciphers y autentica al servidor |

## Fallos habituales de confianza

| Síntoma | Mirar |
|---------|-------|
| Name mismatch | SAN vs hostname/SNI |
| Expired | validity del leaf |
| Incomplete chain | faltan intermedias en el servidor |
| Unknown CA | raíz privada no importada / cadena rota |

## Chuleta

- [TLS](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/tls.md)

[← Home](Home)
