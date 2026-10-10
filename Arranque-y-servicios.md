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

1. **Firmware y cargador.** La máquina elige un disco y el cargador elige un kernel. Cuando el fallo está aquí, el sistema no llega a mostrar el arranque de los servicios: la pantalla se queda en el firmware o en el menú del cargador. Se diagnostica por consola, no por SSH.

2. **Kernel e initramfs.** El kernel carga los controladores mínimos y monta el sistema de ficheros raíz. Un disco que no aparece, un volumen cifrado sin desbloquear o un sistema de ficheros dañado se quedan en este paso. El equipo «arranca» y no llega a la pantalla de login.

3. **systemd como PID 1.** A partir de aquí hay un sistema. systemd arranca el target por defecto (`multi-user` o `graphical`) y, con él, todo lo que ese target pide. Un servicio que falla no para el arranque salvo que algo lo declare como requisito estricto: la máquina llega arriba con ese servicio en `failed`, que es lo que `systemctl --failed` enseña.

4. **Unidades.** Cada servicio, montaje, socket o temporizador es una unidad con su propio resultado. El fallo de una no explica el de otra salvo que haya una dependencia entre ellas: cuando una unidad dice `Dependency failed`, el problema está en la dependencia, no en ella.

5. **journald.** Todo lo anterior deja rastro en el journal, incluido el del arranque anterior si el journal es persistente. Sin eso, un reinicio borra la explicación de por qué se reinició. `journalctl -b` es este arranque; `journalctl -b -1` es el previo.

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

El paralelo con Linux es bastante directo, y conviene tenerlo en la cabeza porque el trabajo real salta de uno a otro. El tipo de inicio es el equivalente de `enable` y `disable`: automático arranca con la máquina, manual solo si alguien lo pide, deshabilitado no arranca. El estado es el equivalente de `is-active`. Las dependencias se consultan en la pestaña del servicio en lugar de en la unidad. Y el registro de Sistema con origen «Service Control Manager» cumple el papel del journal de esa unidad: dice a qué hora se intentó arrancar y con qué error.

La diferencia que más confunde es la recuperación. Windows puede estar configurado para reiniciar un servicio cuando muere, y lo hará en silencio varias veces antes de rendirse. Si solo miras el estado actual, lo ves en ejecución y no ves que lleva la mañana cayéndose. El registro de Sistema tiene cada reinicio; merece la misma mirada que `journalctl -u` en Linux.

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
