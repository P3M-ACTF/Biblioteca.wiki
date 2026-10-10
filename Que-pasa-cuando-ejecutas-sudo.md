# Qué pasa cuando ejecutas sudo

`sudo` parece un prefijo para «hazlo como root». Por debajo hay tres decisiones seguidas, y cada una puede decir que no por un motivo distinto: que no eres quien dices ser, que tu cuenta no tiene permiso para ese comando, o que el comando en sí falla. El mensaje que se ve es parecido en los tres casos. Esta guía separa los tres, y explica por qué a veces la contraseña es correcta y sudo dice que no.

## El recorrido

```mermaid
flowchart TD
  A["Escribes sudo y el comando"]
  B["PAM comprueba tu identidad"]
  C["sudoers decide si ese comando está permitido"]
  D["El intento queda en el registro"]
  E["El comando se ejecuta como root"]
  A --> B
  B --> C
  C --> D
  D --> E
```

**PAM comprueba que eres tú.** sudo no tiene su propia base de contraseñas. Le pide a PAM que autentique a la persona que está sentada, normalmente con la contraseña de su cuenta, no con la de root. PAM es la pieza común: la usa el inicio de sesión, la usa el bloqueo de pantalla y la usa sudo, así que una cuenta bloqueada o una contraseña caducada fallan aquí igual que fallarían al entrar. Si hace poco que ya autenticaste, sudo se acuerda durante unos minutos y no vuelve a preguntar; `sudo -k` le hace olvidar.

**sudoers decide si ese comando está permitido para ti.** Autenticarte solo demuestra quién eres. La regla, en `/etc/sudoers` o en un fichero de `/etc/sudoers.d/`, dice qué puede ejecutar esa cuenta y como quién. La regla puede dejarlo todo (`ALL`) o un comando concreto con su ruta absoluta. Puede exigir contraseña o no (`NOPASSWD`), y puede valer para una persona o para un grupo entero. Si tu permiso te llega por el grupo `sudo` o `wheel`, hace falta que el grupo estuviera en tu sesión cuando entraste: añadirte al grupo no cambia la sesión que ya tienes abierta.

**El intento se registra pase lo que pase.** Tanto si sudo deja ejecutar como si se niega, queda una línea en el registro de autenticación y en el journal, con la cuenta y el comando. Esa línea es el motivo por el que sudo existe en lugar de compartir la contraseña de root: se puede saber quién hizo qué. Por eso una regla `NOPASSWD: ALL` para todo el mundo deshace gran parte del beneficio: sigue habiendo registro, pero ya no hay ni barrera ni intención.

**El comando se ejecuta como root, con un entorno limpio.** sudo no hereda tu `PATH` ni tus variables. Usa un `PATH` fijo (`secure_path`) y limpia el entorno, precisamente para que un `PATH` manipulado no haga ejecutar otro binario. Por eso un comando que a ti te funciona puede no encontrarse bajo sudo, y por eso llamar a un script por su nombre sin ruta depende de dónde esté. Lo que sí hereda es tu identidad de auditoría: el registro de auditd, si está activo, sigue diciendo que fuiste tú aunque el comando corra como root.

## Por qué la contraseña es correcta y sudo dice que no

| Lo que pasa | Dónde se corta | Cómo se comprueba |
|-------------|----------------|-------------------|
| Dice «lo siento, prueba otra vez» tres veces | PAM no acepta la contraseña, o la cuenta está bloqueada. | Entrar con la misma contraseña en otra sesión. Si allí tampoco, no es sudo. |
| Dice que el usuario no está en sudoers | Autenticó bien y no hay ninguna regla para ti. | `sudo -l` con otra cuenta que sí pueda. Mira el grupo (`sudo` en Debian y Ubuntu, `wheel` en RHEL) y si tu sesión lo tiene: `id`. |
| Pide contraseña, la acepta y el comando responde «no encontrado» | La regla dejó pasar y el comando no está en el `PATH` de sudo. | Ruta absoluta del comando, tanto al escribirlo como en la regla. |
| Un compañero añadido al grupo sigue sin poder | Su sesión es anterior al cambio de grupo. | Cerrar la sesión y entrar de nuevo. `id` dentro de la sesión vieja no enseña el grupo nuevo. |
| Una regla nueva no hace efecto | El fichero de `sudoers.d` tiene permisos que sudo rechaza, o un error de sintaxis. | `visudo -c`. sudo ignora en silencio los ficheros con permisos que no sean `0440` de root. |

## Qué se toca y qué no

Las reglas propias van en ficheros separados dentro de `/etc/sudoers.d/`, uno por persona o por equipo, editados siempre con `visudo -f`. `visudo` comprueba la sintaxis antes de guardar: un `/etc/sudoers` roto deja a todo el mundo sin sudo, que en una máquina remota significa quedarse fuera. La plantilla del repositorio es un punto de partida para una regla acotada, no para un `NOPASSWD: ALL`.

El comando permitido conviene que sea el mínimo que la tarea necesita. Permitir `/bin/systemctl restart nginx` es una decisión; permitir `/bin/systemctl` es otra mucho más amplia, porque `systemctl` hace más cosas que reiniciar nginx. Cuando la operación es delicada, un script en `/usr/local/sbin` que haga exactamente eso, y una regla que solo permite ese script, acota mejor que una regla larga.

## Chuletas relacionadas

- [Usuarios, grupos y sudo](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/usuarios-grupos-sudo.md)
- [Autenticación y autorización](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Ciberseguridad/chuletas/autenticacion-autorizacion.md)
- [Auditoría de eventos](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Ciberseguridad/chuletas/auditoria-eventos.md)
- Plantilla: [sudoers.d](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/plantillas/sudoers.d-ejemplo)

[← Home](Home)
