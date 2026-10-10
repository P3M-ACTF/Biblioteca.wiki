# Inicio de sesión en un dominio

Qué pasa desde que escribes la contraseña en un equipo unido al dominio hasta que el escritorio aparece con sus unidades de red y sus políticas. Son varios pasos y cada uno puede fallar por su lado: por eso «no puedo entrar» no es un diagnóstico, es el síntoma. Esta guía los separa. El detalle de cada pieza está en las chuletas; aquí va el hilo.

> [!NOTE]
> Kerberos se explica a alto nivel, lo justo para saber qué se está rompiendo. No entra en cómo atacar el protocolo ni en cómo eludir una directiva.

## El recorrido

```mermaid
flowchart TD
  A["Escribes la contraseña"]
  B["El equipo pregunta al DNS"]
  C["Un controlador comprueba la cuenta"]
  D["El dominio entrega un ticket"]
  E["Se carga el perfil"]
  F["Se aplican las directivas de usuario"]
  A --> B
  B --> C
  C --> D
  D --> E
  E --> F
```

**El equipo tiene que encontrar un controlador.** Antes de comprobar ninguna contraseña, el equipo pregunta a su DNS por los registros de servicio del dominio: quién hace de controlador y en qué puerto. Si los DNS del equipo son los del dominio, la respuesta llega y el resto puede empezar. Si son un DNS público, o un DNS de casa porque el portátil acaba de salir de la oficina, esa pregunta no tiene respuesta y el inicio de sesión ni siquiera llega a comprobar la contraseña. El síntoma es un error de «no se encuentra el dominio» o una espera larga seguida de un fallo, con la contraseña perfectamente bien escrita.

**Un controlador comprueba la cuenta.** Con el controlador localizado, el equipo le presenta las credenciales. El controlador mira si la cuenta existe, si está habilitada, si no está bloqueada y si la contraseña es la actual. Cada uno de esos estados produce un mensaje parecido para la persona y un evento distinto en el registro de Seguridad. Una cuenta bloqueada por un móvil con la contraseña vieja se desbloquea; una contraseña mal puesta no; una cuenta deshabilitada tampoco. Tratarlos igual es el error de este paso.

**El dominio entrega un ticket, no vuelve a pedir la contraseña.** Si la comprobación sale bien, el controlador entrega un ticket de Kerberos: una credencial temporal que el equipo presentará a los servidores de ficheros, al correo y al resto de servicios del dominio. Esos servicios confían en el ticket y no vuelven a ver la contraseña. Por eso, cambiar la contraseña no corta las sesiones que ya tenían ticket, y por eso un desfase de hora de más de unos minutos hace que los tickets se rechacen: el controlador y el equipo no se ponen de acuerdo en si el ticket está dentro de su plazo. Un inicio de sesión que falla solo en un equipo, con la misma cuenta funcionando en el de al lado, tiene en el reloj a su primer sospechoso.

**Se carga el perfil.** Con la identidad ya aceptada, el equipo monta el perfil de la persona: su escritorio, sus documentos, y lo que la organización haya redirigido a la red. Si el perfil es móvil y el servidor de ficheros no responde, el inicio de sesión se queda pensándolo mucho rato y acaba entrando con un perfil temporal. La persona ve un escritorio vacío y cree que se han borrado sus cosas. No se han borrado: no se ha podido cargar el perfil, y trabajar en el temporal no escribe en el de verdad.

**Se aplican las directivas de usuario.** Al entrar, y otra vez cada hora y pico, el equipo aplica la mitad de usuario de las GPO que le tocan por la OU en la que está la cuenta: unidades de red, proxy, scripts de inicio de sesión, certificados. La mitad de equipo ya se aplicó al arrancar, antes de que nadie escribiera la contraseña, y depende de la OU del equipo, no de la de la persona. Si la unidad de red no aparece, la pregunta es si la GPO se aplicó (`gpresult /r` lo dice) y no si la contraseña era correcta: a estas alturas la contraseña ya hizo su trabajo.

## Dónde se rompe

| Lo que ve la persona | El paso que falla | Dónde mirar |
|----------------------|-------------------|-------------|
| «No se puede contactar con un controlador», tras una espera | El DNS no encuentra a los controladores. | DNS configurados en el equipo, y la resolución del registro SRV del dominio. |
| La contraseña se rechaza en todos los equipos | La cuenta: contraseña, bloqueo o cuenta deshabilitada. | El estado de la cuenta en el directorio, y el evento 4740 si está bloqueada. |
| Falla en un equipo y en el de al lado no | La relación de ese equipo con el dominio, o su reloj. | Hora del equipo, y si el equipo sigue teniendo cuenta en el dominio. |
| Entra a un escritorio vacío | El perfil no se pudo cargar. | Conectividad con el servidor que guarda los perfiles, en el momento del inicio. |
| Entra, pero faltan las unidades o el proxy | Las directivas de usuario no se aplicaron. | `gpresult /r`: OU de la cuenta y lista de GPO aplicadas. |

## Chuletas relacionadas

- [Active Directory](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/active-directory.md)
- [DHCP y DNS en Windows Server](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/dhcp-dns-windows-server.md)
- [DNS](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Redes/chuletas/dns.md)
- [Auditoría de eventos](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Ciberseguridad/chuletas/auditoria-eventos.md)
- Runbook: [cuenta bloqueada en AD](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/runbooks/cuenta-bloqueada-ad.md)

[← Home](Home)
