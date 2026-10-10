# Arranque y servicios

Flujo mental desde el boot hasta los logs: Linux (systemd/journal) y paralelo en Windows (SCM / Event Viewer).

> [!NOTE]
> Esta guía enlaza chuletas del repo. No sustituye el manual de tu distro ni procedimientos de recuperación de bootloader.

## Flujo Linux

```mermaid
flowchart TD
  A[Firmware / bootloader]
  B[Kernel + initramfs]
  C[PID 1: systemd]
  D[Targets y dependencias]
  E[Units: service / socket / timer]
  F[journald]
  G[Consulta: journalctl / systemctl]
  A --> B
  B --> C
  C --> D
  D --> E
  E --> F
  F --> G
```

1. **Firmware / bootloader** — carga el kernel.  
2. **Kernel + initramfs** — monta lo esencial y entrega el control a PID 1.  
3. **systemd** — resuelve el target por defecto y arranca unidades.  
4. **Units** — servicios, sockets, timers.  
5. **journald** — consulta con `journalctl`.

| Pregunta (Linux) | Herramienta |
|------------------|-------------|
| ¿Falló alguna unit? | `systemctl --failed` |
| ¿Estado de un servicio? | `systemctl status nombre` |
| ¿Logs del arranque? | `journalctl -b` / `-u nombre` |

## Paralelo Windows

```mermaid
flowchart TD
  W1[Firmware / bootmgr]
  W2[Kernel NT + servicios SCM]
  W3[Tipo de inicio Automatic / Manual / Disabled]
  W4[Dependencias del servicio]
  W5{¿Arranca?}
  W6[System log / Service Control Manager]
  W7[Get-Service / services.msc]
  W8[Recuperación: reinicio / programa / ninguna]
  W1 --> W2
  W2 --> W3
  W3 --> W4
  W4 --> W5
  W5 -->|No| W6
  W5 -->|Sí| W7
  W6 --> W8
```

| Concepto Windows | Dónde mirarlo |
|------------------|---------------|
| Tipo de inicio | Automatic / Automatic (Delayed) / Manual / Disabled |
| Estado | `Get-Service` / `services.msc` |
| Dependencias | pestaña Dependencias en `services.msc` |
| Recuperación | pestaña Recovery (reiniciar servicio, etc.) |
| Si no arranca | Visor de eventos → **System** (origen Service Control Manager) |

```powershell
Get-Service -Name nombre
Get-Service nombre | Format-List *
Get-WinEvent -FilterHashtable @{ LogName='System'; ProviderName='Service Control Manager' } -MaxEvents 20
```

## Chuletas relacionadas

- [systemd / journalctl](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/systemd-journalctl.md)
- [Procesos y señales](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/procesos-senales.md)
- [Logs clásicos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/logs-clasicos.md)
- [Windows: servicios y eventos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-servicios-eventos.md)

[← Home](Home)
