# Primer mes de admin

Dos recorridos de cuatro semanas: **Linux** y **Windows / Windows Server**. Elige el de tu plataforma (o ambos si operas híbrido).

---

## Recorrido Linux

### Semana 1 — Cimientos

1. Guía wiki: [Arranque y servicios](Arranque-y-servicios)  
2. [systemd / journalctl](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/systemd-journalctl.md)  
3. [Procesos y señales](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/procesos-senales.md)  
4. [Usuarios, grupos y sudo](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/usuarios-grupos-sudo.md)  
5. [Permisos POSIX](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-posix.md)

### Semana 2 — Acceso, paquetes y firewall

1. [SSH admin](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/ssh-admin.md)  
2. Plantillas: [sshd](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/plantillas/sshd_config.ejemplo), [sudoers.d](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/plantillas/sudoers.d-ejemplo)  
3. [Paquetes apt/dnf](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/paquetes.md)  
4. [Firewall Linux](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/firewall-linux.md) · plantilla [nftables](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/plantillas/nftables-base.nft)  
5. Runbook: [Máquina nueva](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/maquina-nueva.md)

### Semana 3 — Disco, logs y fallos

1. [FHS y montajes](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/fhs-montajes.md) · [Disco/LVM](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/disco-lvm.md)  
2. [Logs clásicos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/logs-clasicos.md)  
3. Runbooks: [Disco lleno](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/disco-lleno.md) · [Servicio no arranca](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/servicio-no-arranca.md)  
4. [SELinux / AppArmor](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/selinux-apparmor.md)  
5. [Cron, timers y Programador](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/cron-timers.md) (parte Linux)

### Semana 4 — Ampliación

1. [Git diario](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/git-diario.md)  
2. [Bastionado Linux](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/bastionado-linux.md)  
3. Wiki: [Permisos POSIX frente a NTFS](Permisos-POSIX-frente-a-NTFS)

---

## Recorrido Windows / Windows Server

### Semana 1 — Usuarios locales y NTFS

1. [Windows: usuarios y grupos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-usuarios-grupos.md)  
2. [Permisos NTFS](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-ntfs.md)  
3. Wiki: [Permisos POSIX frente a NTFS](Permisos-POSIX-frente-a-NTFS)  
4. Guía: [Arranque y servicios](Arranque-y-servicios) (sección Windows)

### Semana 2 — Servicios, eventos y Programador

1. [Windows: servicios y eventos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-servicios-eventos.md)  
2. [Cron, timers y Programador](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/cron-timers.md) (sección Task Scheduler)  
3. Práctica: servicio fallido → System log (SCM)

### Semana 3 — Roles, updates, firewall y acceso remoto

1. [Windows: roles y actualizaciones](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-roles-actualizaciones.md)  
2. [Windows: firewall y acceso](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-firewall-acceso.md) (RDP / WinRM)  
3. [Bastionado Windows](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/bastionado-windows.md)

### Semana 4 — Active Directory y cierre

1. [Active Directory](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/active-directory.md) (dominio, OU, GPO)  
2. Repaso [Permisos POSIX frente a NTFS](Permisos-POSIX-frente-a-NTFS)  
3. [Glosario](Glosario) — entradas Windows / AD

[← Home](Home) · [Glosario](Glosario)
