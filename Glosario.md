# Glosario

Término, definición de una línea y dónde seguir leyendo. Las **chuletas**, runbooks, plantillas y notas viven en el [repositorio](https://github.com/P3M-ACTF/Biblioteca); las **guías** son páginas de esta wiki.

> [!NOTE]
> Cada sección va en orden alfabético. Si buscas un comando concreto, ve directo a la chuleta; si buscas el hilo entre varias piezas, a la guía.

## Sistemas Linux

| Término | Qué es | Dónde |
|---------|--------|-------|
| ACL POSIX | Permisos adicionales por usuario o grupo que amplían el `rwx` clásico; se leen con `getfacl` y se fijan con `setfacl`. | [permisos-posix](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-posix.md) · [POSIX frente a NTFS](Permisos-POSIX-frente-a-NTFS) |
| AppArmor | Control de acceso obligatorio (MAC) por perfil de programa, habitual en Debian y Ubuntu; cada perfil puede ir en modo `complain` o `enforce`. | [selinux-apparmor](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/selinux-apparmor.md) |
| auditd | Servicio de Linux que registra quién hizo qué según unas reglas (cambios en cuentas, en sudoers, ejecuciones), pensado para investigar después. | [auditoria-eventos](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Ciberseguridad/chuletas/auditoria-eventos.md) |
| Arranque | Secuencia firmware → cargador → kernel → `systemd` como PID 1; el estado de cada paso se lee después en el journal. | [Arranque y servicios](Arranque-y-servicios) · [systemd-journalctl](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/systemd-journalctl.md) |
| chrony | Cliente NTP habitual en servidores: consulta servidores de hora, corrige el reloj y puede servir hora a la red. | [hora-ntp-chrony](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/notas/hora-ntp-chrony.md) · [plantilla chrony.conf](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/plantillas/chrony.conf.ejemplo) |
| Cron | Planificador clásico de tareas por minuto, hora y día; se edita con `crontab -e` o en `/etc/cron.d/`. | [cron-timers](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/cron-timers.md) |
| FHS | Jerarquía estándar de directorios: qué va en `/etc`, `/var`, `/usr`, `/opt` o `/srv` y por qué. | [fhs-montajes](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/fhs-montajes.md) |
| firewalld | Gestor de firewall por zonas (`public`, `internal`…) que usa nftables por debajo; habitual en RHEL, Rocky y Fedora. | [firewall-linux](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/firewall-linux.md) |
| Guest Additions | Controladores y servicios de VirtualBox para el invitado (pantalla, portapapeles, carpetas compartidas); requieren cabeceras del kernel. | [guest-additions-virtualbox](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/guest-additions-virtualbox.md) |
| iptables / iptables-nft | Interfaz histórica de reglas de netfilter; hoy suele ser una capa de compatibilidad que traduce a nftables. | [firewall-linux](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/firewall-linux.md) |
| journal persistente | Configuración de journald (`Storage=persistent`) para que los logs sobrevivan al reinicio en `/var/log/journal`. | [journal-persistente](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/journal-persistente.md) |
| journalctl | Lector del journal de systemd; filtra por unidad, prioridad, arranque o intervalo de tiempo. | [systemd-journalctl](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/systemd-journalctl.md) |
| Logs clásicos | Ficheros de texto en `/var/log` (`auth.log`, `syslog`, `secure`, `messages`) y su rotación con `logrotate`. | [logs-clasicos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/logs-clasicos.md) |
| LVM | Capa de volúmenes lógicos sobre discos: volúmenes físicos (PV), grupos (VG) y volúmenes lógicos (LV) redimensionables. | [disco-lvm](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/disco-lvm.md) |
| Montaje | Asociar un sistema de ficheros a un directorio; se consulta con `findmnt` o `df` y se hace permanente en `/etc/fstab`. | [fhs-montajes](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/fhs-montajes.md) · [carpetas-compartidas-virtualbox](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/carpetas-compartidas-virtualbox.md) |
| nano | Editor de terminal sencillo; admite resaltado de sintaxis en `~/.nanorc` y atajos de guardar y deshacer. | [nano-sintaxis-atajos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/nano-sintaxis-atajos.md) |
| netfilter | Subsistema del kernel que filtra y traduce paquetes; firewalld, nftables, ufw e iptables son distintas formas de hablar con él. | [firewall-linux](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/firewall-linux.md) |
| NFS | Protocolo para compartir carpetas entre sistemas Linux; el acceso se concede por la IP del cliente y la identidad viaja por el UID. | [compartir-samba-nfs](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/compartir-samba-nfs.md) |
| nftables | Sintaxis actual de reglas de netfilter (`nft`), con tablas, cadenas y conjuntos; base de firewalld y ufw modernos. | [firewall-linux](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/firewall-linux.md) · [plantilla nftables-base.nft](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/plantillas/nftables-base.nft) |
| nice / renice | Prioridad de planificación de un proceso: valores altos ceden CPU, valores negativos la reclaman. | [procesos-senales](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/procesos-senales.md) |
| Paquete | Unidad de software que gestiona `apt` (Debian, Ubuntu) o `dnf` (RHEL, Fedora): consultar, instalar, actualizar y limpiar. | [paquetes](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/paquetes.md) |
| PATH | Variable de entorno con la lista de directorios donde el shell busca ejecutables, en orden. | [entorno-path](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/entorno-path.md) |
| Permisos especiales | setuid, setgid y sticky bit: cambian con qué identidad corre un binario o quién puede borrar en un directorio. | [permisos-posix](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-posix.md) |
| Proceso y señal | Programa en ejecución (PID) y la forma de pedirle algo: `SIGTERM` para terminar con orden, `SIGKILL` como último recurso. | [procesos-senales](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/procesos-senales.md) |
| Samba | Implementación de SMB en Linux: presenta carpetas como recursos de red de Windows, con permisos propios además de los del sistema de ficheros. | [compartir-samba-nfs](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/compartir-samba-nfs.md) |
| SELinux | MAC por etiquetas y contextos, habitual en RHEL y derivados; modos `enforcing`, `permissive` y `disabled`. | [selinux-apparmor](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/selinux-apparmor.md) |
| SSH | Acceso remoto cifrado; claves en lugar de contraseñas, `~/.ssh/config` para alias y `sshd_config` para endurecer el servidor. | [ssh-admin](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/ssh-admin.md) · [plantilla sshd_config](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/plantillas/sshd_config.ejemplo) |
| sudo / sudoers.d | Ejecutar como otro usuario con registro; las reglas van en fragmentos de `/etc/sudoers.d/` editados con `visudo`. | [usuarios-grupos-sudo](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/usuarios-grupos-sudo.md) · [plantilla sudoers.d](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/plantillas/sudoers.d-ejemplo) |
| Swap | Espacio de intercambio en partición o fichero que amplía la memoria; se activa con `swapon` y se fija en `fstab`. | [swap-fichero](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/swap-fichero.md) |
| systemd | Gestor de servicios y PID 1 de la mayoría de distribuciones; `systemctl` arranca, para y habilita unidades. | [Arranque y servicios](Arranque-y-servicios) · [systemd-journalctl](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/systemd-journalctl.md) |
| Timer systemd | Alternativa a cron integrada en systemd: una unidad `.timer` dispara una `.service` y deja rastro en el journal. | [cron-timers](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/cron-timers.md) |
| ufw | Interfaz simplificada de firewall para un solo host, típica de Ubuntu y VPS; genera reglas de nftables o iptables. | [firewall-linux](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/firewall-linux.md) |
| Unit | Fichero de systemd que describe un servicio, socket, montaje o timer; se inspecciona con `systemctl status` y `systemctl cat`. | [systemd-journalctl](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/systemd-journalctl.md) · [runbook servicio-no-arranca](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/servicio-no-arranca.md) |
| Usuario y grupo | Identidad (UID) y pertenencias (GID) que deciden qué permisos aplican; `id`, `getent`, `useradd`, `usermod`. | [usuarios-grupos-sudo](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/usuarios-grupos-sudo.md) |

## Windows y Active Directory

| Término | Qué es | Dónde |
|---------|--------|-------|
| Active Directory | Servicio de directorio de Microsoft: usuarios, equipos y políticas centralizados en un dominio. | [active-directory](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/active-directory.md) |
| Ámbito (DHCP) | Rango de direcciones que un servidor DHCP puede repartir en una subred, junto con la máscara, la puerta de enlace y los DNS. | [dhcp-dns-windows-server](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/dhcp-dns-windows-server.md) |
| Controlador de dominio | Servidor que ejecuta AD DS y autentica a usuarios y equipos del dominio; suele haber al menos dos. | [active-directory](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/active-directory.md) |
| Cuenta local / de dominio | Una cuenta local existe solo en ese equipo; una de dominio la gestiona AD y sirve en cualquier equipo unido. | [windows-usuarios-grupos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-usuarios-grupos.md) · [active-directory](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/active-directory.md) |
| DACL | Lista de control de acceso discrecional de un objeto NTFS: quién puede hacer qué, con herencia desde la carpeta padre. | [permisos-ntfs](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-ntfs.md) · [POSIX frente a NTFS](Permisos-POSIX-frente-a-NTFS) |
| DHCP | Servicio que entrega a cada equipo su dirección, máscara, puerta de enlace y DNS; en un dominio, los DNS que entrega tienen que ser los del propio dominio. | [dhcp-dns-windows-server](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/dhcp-dns-windows-server.md) |
| Fichero `.reg` | Exportación de claves del Registro que se importa con `regedit`; cada nota de Windows del repo lleva el suyo. | [notas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/README.md) |
| GPO | Objeto de directiva de grupo: configuración que AD aplica a usuarios o equipos de una OU. | [active-directory](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/active-directory.md) |
| Herencia NTFS | Los permisos de una carpeta se propagan a su contenido salvo que se corte la herencia explícitamente. | [permisos-ntfs](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-ntfs.md) |
| icacls | Herramienta de línea de comandos para ver y modificar DACL de ficheros y carpetas. | [permisos-ntfs](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-ntfs.md) |
| Inicio rápido | Hibernación parcial del kernel de Windows (`HiberbootEnabled`); conviene desactivarla en arranque dual. | [windows-inicio-rapido](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/windows-inicio-rapido.md) |
| Kerberos | Protocolo con el que un dominio autentica: el controlador entrega un ticket y el equipo lo presenta a los servicios en lugar de volver a mandar la contraseña. | [Inicio de sesión en un dominio](Inicio-de-sesion-en-un-dominio) · [active-directory](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/active-directory.md) |
| LDAP | Protocolo para leer y escribir el directorio (puertos 389 y 636). Active Directory lo habla; una consulta LDAP no inicia sesión ni aplica directivas. | [active-directory](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/active-directory.md) |
| OU | Unidad organizativa: contenedor de AD para agrupar objetos y aplicarles GPO y delegación. | [active-directory](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/active-directory.md) |
| pipeline | Encadenamiento de cmdlets de PowerShell que se pasan objetos, no texto: cada paso filtra o transforma propiedades. | [powershell-basico](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/powershell-basico.md) |
| PowerShell | Shell de Windows en el que los comandos devuelven objetos con propiedades, y la ayuda se consulta con `Get-Help`. | [powershell-basico](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/powershell-basico.md) |
| Programador de tareas | Equivalente de cron en Windows: tareas con desencadenador, acción y cuenta de ejecución. | [cron-timers](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/cron-timers.md) |
| RDP | Escritorio remoto por el puerto 3389; se habilita por rol y se limita en el firewall. | [windows-firewall-acceso](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-firewall-acceso.md) |
| Reserva (DHCP) | Dirección fija asignada a una MAC concreta desde el servidor, de modo que el equipo sigue siendo cliente DHCP y siempre recibe la misma IP. | [dhcp-dns-windows-server](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/dhcp-dns-windows-server.md) |
| Rol y característica | Función que añade Server Manager a un Windows Server (AD DS, DNS, DHCP, IIS…) frente a componentes auxiliares. | [windows-roles-actualizaciones](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-roles-actualizaciones.md) |
| Server Manager | Consola de Windows Server para añadir roles, ver el estado de servicios y gestionar varios servidores. | [windows-roles-actualizaciones](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-roles-actualizaciones.md) |
| Servicio de Windows | Proceso en segundo plano gestionado por `services.msc` o `Get-Service`; equivalente a una unit de systemd. | [windows-servicios-eventos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-servicios-eventos.md) · [Arranque y servicios](Arranque-y-servicios) |
| Ticket (Kerberos) | Credencial temporal que entrega el controlador tras comprobar la contraseña; los servicios la aceptan sin volver a ver la contraseña. | [Inicio de sesión en un dominio](Inicio-de-sesion-en-un-dominio) |
| UAC | Control de cuentas de usuario: pide elevación antes de ejecutar algo como administrador. | [windows-usuarios-grupos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-usuarios-grupos.md) |
| Visor de eventos | Registros System, Security y Application de Windows; se consultan con `eventvwr.msc` o `Get-WinEvent`. | [windows-servicios-eventos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-servicios-eventos.md) |
| winget | Gestor de paquetes de línea de comandos de Windows: buscar, instalar y actualizar programas por su identificador. | [windows-winget](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/notas/windows-winget.md) |
| Windows Firewall | Firewall de host con perfiles de dominio, privado y público; reglas con `Get-NetFirewallRule`. | [windows-firewall-acceso](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-firewall-acceso.md) |
| Windows Update | Ciclo de parches de Microsoft; en servidores se controla la ventana de reinicio y se revisa el historial. | [windows-roles-actualizaciones](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-roles-actualizaciones.md) |
| WinRM | Administración remota por PowerShell (puertos 5985 y 5986); se habilita y limita como RDP. | [windows-firewall-acceso](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/windows-firewall-acceso.md) |
| Zona DNS | Conjunto de registros de un dominio que guarda un servidor DNS; en Active Directory va integrada en el directorio y la replican los controladores. | [dhcp-dns-windows-server](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/dhcp-dns-windows-server.md) · [dns](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/dns.md) |

## Redes

| Término | Qué es | Dónde |
|---------|--------|-------|
| BGP | Protocolo con el que las redes se anuncian prefijos entre organizaciones. Elige por política, no por el camino más corto. | [enrutamiento-dinamico](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/enrutamiento-dinamico.md) |
| Cabecera HTTP | Pares clave-valor que acompañan a la petición o respuesta (`Host`, `Content-Type`, `Location`…). | [http](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/http.md) |
| Captura | Lectura de tráfico con `tcpdump` o Wireshark para ver qué pasa de verdad por el cable. | [captura](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/captura.md) |
| CIDR | Notación `dirección/prefijo` que indica cuántos bits son de red; sustituye a la máscara en puntos. | [direccionamiento](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/direccionamiento.md) |
| Código de estado HTTP | Número de tres cifras de la respuesta: 2xx correcto, 3xx redirección, 4xx error del cliente, 5xx error del servidor. | [http](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/http.md) |
| Diagnóstico | Secuencia de comprobación: interfaz, ruta, DNS, puerto y aplicación, con `ip`, `ping`, `mtr`, `ss` o sus equivalentes en PowerShell. | [diagnostico](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/diagnostico.md) |
| DNS | Traducción de nombres a direcciones; se consulta con `dig` o `Resolve-DnsName` y se cachea en varios niveles. | [dns](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/dns.md) · [Camino de un paquete](Camino-de-un-paquete) |
| Estado TCP | Fase de una conexión (`LISTEN`, `ESTABLISHED`, `TIME_WAIT`…) tal como la muestra `ss -tan`. | [modelo-puertos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/modelo-puertos.md) |
| Filtro de visualización | Expresión de Wireshark para quedarse solo con el tráfico que interesa, distinta del filtro de captura. | [captura](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/captura.md) |
| Gateway | Router al que se envía todo lo que no está en la red local; aparece como ruta por defecto. | [direccionamiento](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/direccionamiento.md) · [nat-enrutado](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/nat-enrutado.md) |
| HTTP | Protocolo de la web: método, ruta, cabeceras y cuerpo en cada petición; `curl -v` lo muestra entero. | [http](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/http.md) |
| Máscara de red | Separa la parte de red de la de host en una dirección IPv4; equivale al prefijo CIDR. | [direccionamiento](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/direccionamiento.md) |
| Modelo OSI / TCP-IP | Dos formas de dividir la comunicación en capas; OSI tiene siete y TCP/IP cuatro, y se usan para situar cada protocolo. | [modelo-puertos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/modelo-puertos.md) · [Mapa de protocolos](Mapa-de-protocolos) |
| NAT | Traducción de direcciones en el router: muchas IP privadas salen con una pública y vuelven por la tabla de conexiones. | [nat-enrutado](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/nat-enrutado.md) · [Camino de un paquete](Camino-de-un-paquete) |
| NAT de máquina virtual | Modo en el que el hipervisor traduce la salida de la virtual: ella navega y desde la red nadie puede iniciar conexión hacia ella. | [virtualizacion-redes-vm](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/virtualizacion-redes-vm.md) |
| OSPF | Protocolo de enrutamiento interior: los routers se intercambian el estado de sus enlaces y calculan el camino de menor coste. | [enrutamiento-dinamico](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/enrutamiento-dinamico.md) |
| Puente (máquina virtual) | Modo en el que la virtual queda en la misma red que el anfitrión y el resto de equipos la ven como un equipo más. | [virtualizacion-redes-vm](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/virtualizacion-redes-vm.md) |
| Puerto | Número de 16 bits que identifica un servicio en una IP; los conocidos van del 0 al 1023. | [modelo-puertos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/modelo-puertos.md) |
| QUIC | Transporte cifrado sobre UDP en el que viaja HTTP/3. Si el UDP 443 no pasa, el navegador suele volver a HTTP/2 sobre TCP. | [http](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/http.md) |
| Registro DNS | Tipo de respuesta: `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `PTR`; cada uno responde a una pregunta distinta. | [dns](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/dns.md) |
| RIP | Protocolo de enrutamiento sencillo: anuncia redes con un contador de saltos y descarta lo que pasa de 15. Vale para redes pequeñas. | [enrutamiento-dinamico](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/enrutamiento-dinamico.md) |
| Ruta | Entrada de la tabla de enrutado que dice por qué interfaz y gateway sale un destino; `ip route` la muestra. | [nat-enrutado](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/nat-enrutado.md) |
| SNI | Extensión de TLS con la que el cliente indica el nombre del sitio al conectar, para que un servidor sirva varios certificados. | [tls](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/tls.md) · [Cadena de confianza TLS](Cadena-de-confianza-TLS) |
| Troncal (trunk) | Enlace entre switches que transporta varias VLAN a la vez, marcando cada trama con su número mediante 802.1Q. | [vlan-switching](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/vlan-switching.md) |
| Túnel | Conexión cifrada entre dos extremos dentro de la cual viaja otro tráfico; es lo que construye una VPN. | [vpn-conceptos](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/vpn-conceptos.md) |
| VLAN | Red virtual que aísla un grupo de puertos del switch del resto, aunque compartan el mismo aparato físico; suele tener su propia subred. | [vlan-switching](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/vlan-switching.md) · [Capas de firewall en la empresa](Capas-de-firewall-en-la-empresa) |
| VPN | Túnel que mete el tráfico de un equipo o una sede hasta la red de la organización; las rutas que instala deciden qué destinos pasan por ella. | [vpn-conceptos](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/vpn-conceptos.md) |

## Ciberseguridad

| Término | Qué es | Dónde |
|---------|--------|-------|
| 3-2-1 | Regla de copias: tres copias, en dos soportes distintos, una fuera del sitio. | [copias-seguridad](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/copias-seguridad.md) |
| Autenticación | Comprobar quién eres: algo que sabes, tienes o eres. | [autenticacion-autorizacion](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/autenticacion-autorizacion.md) |
| Autorización | Decidir qué puede hacer alguien ya autenticado; permisos, roles y mínimo privilegio. | [autenticacion-autorizacion](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/autenticacion-autorizacion.md) |
| Bastionado Linux | Lista de endurecimiento del host: actualizaciones, SSH por clave, firewall, cuentas y logs. | [bastionado-linux](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/bastionado-linux.md) · [runbook maquina-nueva](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/maquina-nueva.md) |
| Bastionado Windows | Lo mismo para Windows: cuentas, Windows Update, firewall, NTFS, eventos y copias. | [bastionado-windows](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/bastionado-windows.md) |
| CA (autoridad de certificación) | Entidad que firma certificados; la raíz vive en el almacén del sistema y las intermedias enlazan raíz y hoja. | [tls](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/tls.md) · [Cadena de confianza TLS](Cadena-de-confianza-TLS) |
| Certificado hoja | Certificado del servidor concreto, con su nombre en el SAN; es el último eslabón de la cadena. | [Cadena de confianza TLS](Cadena-de-confianza-TLS) |
| Certificado intermedio | Certificado firmado por la raíz que a su vez firma las hojas; si falta en el servidor, la cadena no valida. | [Cadena de confianza TLS](Cadena-de-confianza-TLS) |
| Cifrado asimétrico | Par de claves pública y privada; sirve para intercambiar claves y para firmar, no para cifrar grandes volúmenes. | [cifrado-hash-firma](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/cifrado-hash-firma.md) |
| Cifrado simétrico | Una sola clave compartida para cifrar y descifrar; rápido, y es lo que TLS usa tras el handshake. | [cifrado-hash-firma](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/cifrado-hash-firma.md) |
| Contención | Fase de la respuesta a incidentes en la que se para el daño: aislar, revocar sesiones, cortar accesos. | [De la alerta al informe](De-la-alerta-al-informe) · [respuesta-incidentes](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/respuesta-incidentes.md) |
| CVE | Identificador público de una vulnerabilidad (`CVE-2026-12345`), para que todo el mundo se refiera a la misma con independencia del fabricante. | [vulnerabilidades-parches](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Ciberseguridad/chuletas/vulnerabilidades-parches.md) |
| CVSS | Puntuación de 0 a 10 que estima la gravedad de un CVE por cómo se explota y qué impacto tiene; no dice si a ti te afecta. | [vulnerabilidades-parches](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Ciberseguridad/chuletas/vulnerabilidades-parches.md) |
| Firma digital | Hash de un mensaje cifrado con la clave privada; prueba origen e integridad. | [cifrado-hash-firma](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/cifrado-hash-firma.md) |
| Handshake TLS | Negociación inicial: versión, cifrados, certificado, intercambio de clave; después todo va cifrado con clave simétrica. | [tls](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/tls.md) · [Cadena de confianza TLS](Cadena-de-confianza-TLS) |
| Hash | Huella de longitud fija de un dato; no se invierte y sirve para integridad y para guardar contraseñas (con sal). | [cifrado-hash-firma](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/cifrado-hash-firma.md) |
| Incidente | Suceso que compromete confidencialidad, integridad o disponibilidad y que se gestiona por fases. | [De la alerta al informe](De-la-alerta-al-informe) · [respuesta-incidentes](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/respuesta-incidentes.md) |
| MFA | Autenticación con dos o más factores de tipo distinto; frena el robo de contraseñas. | [autenticacion-autorizacion](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/autenticacion-autorizacion.md) |
| Mínimo privilegio | Dar solo los permisos que hacen falta para la tarea y retirarlos después. | [autenticacion-autorizacion](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/autenticacion-autorizacion.md) |
| OWASP Top 10 | Lista de las diez categorías de riesgo más frecuentes en aplicaciones web; aquí, nombre e impacto, sin explotación. | [owasp-top10](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/owasp-top10.md) |
| SAN | Campo del certificado con los nombres de host para los que es válido; el navegador compara con la URL. | [Cadena de confianza TLS](Cadena-de-confianza-TLS) |
| Secreto | Contraseña, clave o token que nunca va en el código ni en el repositorio; se inyecta por entorno o gestor. | [secretos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/secretos.md) |
| TLS | Protocolo que cifra y autentica la conexión (HTTPS y otros); versiones recomendadas 1.2 y 1.3. | [tls](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/tls.md) · [Cadena de confianza TLS](Cadena-de-confianza-TLS) |

## Herramientas y flujo de trabajo

| Término | Qué es | Dónde |
|---------|--------|-------|
| Alias de shell | Nombre corto para un comando largo; el repo trae ficheros para bash, zsh y sh y la forma de cargarlos. | [shell](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/shell/README.md) |
| Chuleta | Referencia rápida de un tema, escaneable, con tablas y comandos; el formato principal del repositorio. | [chuletas de Sistemas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/README.md) |
| Commit | Instantánea con autor, fecha y mensaje; en Biblioteca siempre con la identidad de PEM. | [git-diario](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/git-diario.md) · [Trabajo con Git en Biblioteca](Trabajo-con-Git-en-Biblioteca) |
| Git | Control de versiones distribuido; aquí, el uso diario: `status`, `commit`, `pull`, `push`, `stash`. | [git-diario](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/git-diario.md) |
| Guía | Página de esta wiki que une varias chuletas con un hilo narrativo y un diagrama. | [Home](Home) |
| Mapa de protocolos | Lista de las siete capas OSI y de las familias de protocolos, con un grafo Mermaid por familia. | [Mapa de protocolos](Mapa-de-protocolos) · [en el repo](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/mapa-protocolos/README.md) |
| Nota suelta | Receta corta e independiente que resuelve una sola tarea (un `.reg`, un ajuste de journald). | [notas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/README.md) |
| Plantilla | Fichero de configuración copiable para revisar y adaptar (`sshd_config`, `sudoers.d`, nftables). | [plantillas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/plantillas/README.md) |
| Ramas `main` y `dev` | Las dos únicas ramas del repositorio: `dev` recibe el trabajo y `main` lo publica tras el merge. | [Trabajo con Git en Biblioteca](Trabajo-con-Git-en-Biblioteca) · [CONTRIBUTING](https://github.com/P3M-ACTF/Biblioteca/blob/main/CONTRIBUTING.md) |
| Runbook | Procedimiento operativo paso a paso para una situación concreta; enlaza chuletas, no las repite. | [runbooks](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/README.md) · [Dónde mira un admin cuando algo falla](Donde-mira-un-admin-cuando-algo-falla) |

## Dónde está cada cosa

| Tipo | Índice |
|------|--------|
| Chuletas de Sistemas | [Sistemas Operativos/chuletas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/README.md) |
| Chuletas de Redes | [Redes/chuletas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Redes/chuletas/README.md) |
| Chuletas de Ciberseguridad | [Ciberseguridad/chuletas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/README.md) |
| Runbooks | [Sistemas Operativos/runbooks](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/runbooks/README.md) |
| Plantillas | [Sistemas Operativos/plantillas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/plantillas/README.md) |
| Notas sueltas | [Sistemas Operativos/notas](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/notas/README.md) |
| Aliases de shell | [Sistemas Operativos/shell](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/shell/README.md) |
| Guías | [Home](Home) |

## Itinerarios

- [Primer mes de admin](Primer-mes-de-admin)
- [Primer mes de redes](Primer-mes-de-redes)
- [Primer mes de defensa](Primer-mes-de-defensa)

[← Home](Home)
