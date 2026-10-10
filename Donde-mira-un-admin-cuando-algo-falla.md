# Dónde mira un admin cuando algo falla

Del síntoma al runbook o la chuleta que toca. Linux primero, con el equivalente en Windows cuando lo hay. No sustituye a la monitorización: es el orden de preguntas cuando llega el aviso.

> [!NOTE]
> Antes de cambiar nada, apunta hora, máquina y síntoma exacto. Si luego hay que escalar a incidente, ese apunte es la primera línea del informe ([De la alerta al informe](De-la-alerta-al-informe)).

## Flujo

```mermaid
flowchart TD
  S["Llega el aviso"]
  Q1{"¿Responde la máquina?"}
  RED["Red o acceso"]
  Q2{"¿Hay espacio en disco?"}
  DISCO["Disco lleno"]
  Q3{"¿El servicio está activo?"}
  SERV["Servicio caído"]
  Q4{"¿Puede leer o escribir donde debe?"}
  PERM["Permisos"]
  APP["Problema de la aplicación o de datos"]
  S --> Q1
  Q1 -- No --> RED
  Q1 -- Sí --> Q2
  Q2 -- No --> DISCO
  Q2 -- Sí --> Q3
  Q3 -- No --> SERV
  Q3 -- Sí --> Q4
  Q4 -- No --> PERM
  Q4 -- Sí --> APP
```

## Cada rama, en una tabla

| Rama | Primera comprobación (Linux) | Equivalente Windows | A dónde ir |
|------|------------------------------|---------------------|------------|
| **Red o acceso** | `ping`, `ip a`, `ip route`, `ss -tlnp`; `ssh -v` si no entras | `Test-NetConnection`, `Get-NetIPAddress`, `Get-NetFirewallRule` | [diagnostico](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/diagnostico.md) · [ssh-admin](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/ssh-admin.md) · [firewall-linux](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/firewall-linux.md) · [windows-firewall-acceso](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-firewall-acceso.md) |
| **Disco lleno** | `df -h`, `df -i`, `du -xsh /var/*` ordenado con `sort -h` | Explorador o `Get-PSDrive`; limpieza de `C:\Windows\Temp` y WinSxS | [runbook disco-lleno](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/disco-lleno.md) · [disco-lvm](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/disco-lvm.md) · [logs-clasicos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/logs-clasicos.md) |
| **Servicio caído** | `systemctl status`, `journalctl -u <unit> -b`, `systemctl cat <unit>` | `Get-Service`, Visor de eventos (System y Application) | [runbook servicio-no-arranca](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/servicio-no-arranca.md) · [systemd-journalctl](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/systemd-journalctl.md) · [windows-servicios-eventos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-servicios-eventos.md) · [Arranque y servicios](Arranque-y-servicios) |
| **Permisos** | `ls -l`, `getfacl`, `id <usuario>`; si hay MAC, `ausearch -m avc` o `dmesg` para AppArmor | `icacls`, pestaña Seguridad, cuenta con la que corre el servicio | [permisos-posix](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-posix.md) · [permisos-ntfs](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-ntfs.md) · [selinux-apparmor](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/selinux-apparmor.md) · [POSIX frente a NTFS](Permisos-POSIX-frente-a-NTFS) |
| **Aplicación o datos** | Logs propios de la aplicación, `curl -v` contra el servicio, estado de dependencias (base de datos, DNS) | Registro Application, logs del producto | [http](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/http.md) · [dns](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/dns.md) · [Camino de un paquete](Camino-de-un-paquete) |

## Tres preguntas que ahorran tiempo

| Pregunta | Por qué importa |
|----------|-----------------|
| ¿Qué cambió hace poco? | Actualización, despliegue, cambio de firewall o de certificado. `journalctl --since`, historial de paquetes, Windows Update. |
| ¿Falla solo aquí? | Si otro host del mismo segmento funciona, descarta red y DNS y vuelve al servicio. |
| ¿Es el servicio o lo que tiene debajo? | Un `502` del proxy suele ser el backend; un disco al 100 % tumba cosas que no parecen de disco. |

## Cuándo deja de ser una avería

Si aparecen cuentas desconocidas, procesos que no cuadran, tráfico saliente raro o ficheros modificados sin razón, cambia de guía: [De la alerta al informe](De-la-alerta-al-informe). A partir de ahí se preserva antes de reparar.

## Relacionado

- [Runbooks](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/README.md) — los tres procedimientos completos.
- [Primer mes de admin](Primer-mes-de-admin) — si alguna rama suena a chino, ahí está el orden para aprenderla.

[← Home](Home)
