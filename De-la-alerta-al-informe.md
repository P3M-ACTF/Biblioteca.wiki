# De la alerta al informe

Hilo conductor de la respuesta a incidentes: de la preparación al cierre, y qué evidencia conviene guardar (alto nivel). Linux y Windows.

> [!NOTE]
> Marco de proceso defensivo. No describe técnicas ofensivas ni explotación. Adapta roles y escalado a tu organización.

## Flujo

```mermaid
flowchart LR
  P[Preparar]
  D[Detectar e identificar]
  C[Contener]
  E[Erradicar]
  R[Recuperar]
  L[Lecciones aprendidas]
  P --> D
  D --> C
  C --> E
  E --> R
  R --> L
  L -.-> P
```

## Fases (resumen)

| Fase | Pregunta | Salida útil |
|------|----------|-------------|
| **Preparar** | ¿Listos? | contactos, inventarios, backups, canales |
| **Detectar** | ¿Qué ocurre y con qué alcance? | clasificación y severidad |
| **Contener** | ¿Cómo paramos el daño? | aislamiento, revocación de sesiones |
| **Erradicar** | ¿Cuál era el vector? | causa cerrada, parches, persistencia eliminada |
| **Recuperar** | ¿Servicio de vuelta con confianza? | restore, vigilancia extra |
| **Lecciones** | ¿Qué mejoramos? | post-mortem y acciones |

## Evidencia a registrar (alto nivel)

| Qué | Para qué |
|-----|----------|
| Timeline UTC (quién / qué / cuándo) | Correlación y informe |
| Sistemas afectados y síntomas | Alcance |
| Acciones de contención | Reproducir decisiones |
| Fuentes de log consultadas | Trazabilidad |
| Estado de backups / restore | Recuperación verificable |

### Dónde mirar logs

| Plataforma | Fuentes típicas |
|------------|-----------------|
| **Linux** | `journalctl`, `/var/log` (auth, syslog…) |
| **Windows** | Visor de eventos (`eventvwr.msc`): **System**, **Security**, **Application**; `Get-WinEvent` |

No alteres originales si hay investigación: copia, anota y calcula huellas cuando tu procedimiento lo pida.

## Chuletas relacionadas

- [Respuesta a incidentes](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/respuesta-incidentes.md)
- [Logs clásicos](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/logs-clasicos.md)
- [Windows: servicios y eventos](https://github.com/P3M-ACTF/Biblioteca/blob/dev/Sistemas%20Operativos/chuletas/windows-servicios-eventos.md)
- [Copias de seguridad](https://github.com/P3M-ACTF/Biblioteca/blob/main/Ciberseguridad/chuletas/copias-seguridad.md)

[← Home](Home)
