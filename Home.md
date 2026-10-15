# Biblioteca — mapa de referencia

Guías narrativas de la [Biblioteca](https://github.com/P3M-ACTF/Biblioteca) (Sistemas, Redes y Ciberseguridad). Las **chuletas**, los runbooks, las plantillas y las notas viven en el repositorio; esta wiki enlaza flujos y contexto.

> [!NOTE]
> Usa una **chuleta** para consultar un comando o tabla al momento. Usa una **guía** (esta wiki) cuando necesites el hilo conductor entre varias piezas. Si no sabes cómo se llama lo que buscas, empieza por el [Glosario](Glosario).

## Mapa por área

| Área | Guía en la wiki | Chuletas en el repo |
|------|-----------------|---------------------|
| **Sistemas** | [Arranque y servicios](Arranque-y-servicios) | [Sistemas Operativos/chuletas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/README.md) |
| **Redes** | [Camino de un paquete](Camino-de-un-paquete) | [Redes/chuletas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/README.md) |
| **Ciberseguridad** | [De la alerta al informe](De-la-alerta-al-informe) | [Ciberseguridad/chuletas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/README.md) |

## Más allá de las chuletas

| Tipo | Qué es | Dónde |
|------|--------|-------|
| **Runbooks** | Procedimientos paso a paso para una situación concreta | [Sistemas Operativos/runbooks](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/README.md) · guía [Dónde mira un admin cuando algo falla](Donde-mira-un-admin-cuando-algo-falla) |
| **Plantillas** | Ficheros de configuración copiables (`sshd_config`, `sudoers.d`, nftables) | [Sistemas Operativos/plantillas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/plantillas/README.md) |
| **Notas sueltas** | Recetas cortas e independientes, incluidos los `.reg` de Windows | [Sistemas Operativos/notas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/README.md) |
| **Aliases de shell** | Ficheros para bash, zsh y sh y cómo cargarlos | [Sistemas Operativos/shell](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/shell/README.md) |

## Guías

1. [Arranque y servicios](Arranque-y-servicios) — boot → systemd → journal; servicios en Windows  
2. [Camino de un paquete](Camino-de-un-paquete) — DNS → enrutado/NAT → HTTP  
3. [De la alerta al informe](De-la-alerta-al-informe) — fases de respuesta a incidentes  
4. [Permisos POSIX frente a NTFS](Permisos-POSIX-frente-a-NTFS) — esquema comparativo  
5. [Cadena de confianza TLS](Cadena-de-confianza-TLS) — certificado, CA, handshake  
6. [Dónde mira un admin cuando algo falla](Donde-mira-un-admin-cuando-algo-falla) — del síntoma al runbook o la chuleta  
7. [Trabajo con Git en Biblioteca](Trabajo-con-Git-en-Biblioteca) — ramas `main` y `dev`, autoría y merge  
8. [Inicio de sesión en un dominio](Inicio-de-sesion-en-un-dominio) — del DNS al ticket y a la directiva  
9. [Capas de cortafuegos en la empresa](Capas-de-firewall-en-la-empresa) — perímetro, VLAN y host  
10. [Qué pasa cuando ejecutas sudo](Que-pasa-cuando-ejecutas-sudo) — PAM, sudoers y el registro  
11. [Mapa de protocolos](Mapa-de-protocolos) — en qué capa vive cada familia  

## Itinerarios y glosario

- [Primer mes de admin](Primer-mes-de-admin)  
- [Primer mes de redes](Primer-mes-de-redes)  
- [Primer mes de defensa](Primer-mes-de-defensa)  
- [Glosario](Glosario)

## Repositorio

Código, chuletas, runbooks y plantillas: **[P3M-ACTF/Biblioteca](https://github.com/P3M-ACTF/Biblioteca)**. Cómo colaborar: [CONTRIBUTING](https://github.com/P3M-ACTF/Biblioteca/blob/main/CONTRIBUTING.md).
