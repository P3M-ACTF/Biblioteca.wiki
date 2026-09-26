# Arranque y servicios

Flujo mental desde el boot hasta el journal: qué arranca, quién lo gestiona y dónde mirar cuando falla.

> [!NOTE]
> Esta guía enlaza chuletas del repo. No sustituye el manual de tu distro ni procedimientos de recuperación de bootloader.

## Flujo

```mermaid
flowchart TD
  A[Firmware / bootloader] --> B[Kernel + initramfs]
  B --> C[PID 1: systemd]
  C --> D[Targets y dependencias]
  D --> E[Units: service / socket / timer]
  E --> F[journald]
  F --> G[Consulta: journalctl / systemctl]
```

## Lectura del diagrama

1. **Firmware / bootloader** — carga el kernel.  
2. **Kernel + initramfs** — monta lo esencial y entrega el control a PID 1.  
3. **systemd** — resuelve el target por defecto y arranca unidades según dependencias.  
4. **Units** — servicios, sockets, timers, etc.  
5. **journald** — recoge stdout/stderr y mensajes estructurados; se consulta con `journalctl`.

## Qué mirar si algo no sube

| Pregunta | Herramienta |
|----------|-------------|
| ¿Falló alguna unit? | `systemctl --failed` |
| ¿Estado de un servicio? | `systemctl status nombre` |
| ¿Logs del arranque actual? | `journalctl -b` / `-u nombre` |
| ¿Proceso vivo pero raro? | `ps` / señales (chuleta de procesos) |

## Chuletas relacionadas

- [systemd / journalctl](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/systemd-journalctl.md)
- [Procesos y señales](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/procesos-senales.md)
- [Logs clásicos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/logs-clasicos.md)

[← Home](Home)
