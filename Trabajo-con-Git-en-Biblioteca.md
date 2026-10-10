# Trabajo con Git en Biblioteca

Cómo se mueve el contenido dentro del repositorio: dos ramas, una identidad y un merge cuando se pide. Los comandos están en la chuleta [git-diario](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/git-diario.md); aquí va la regla de la casa.

> [!NOTE]
> Si colaboras desde fuera, el camino es el de [CONTRIBUTING](https://github.com/P3M-ACTF/Biblioteca/blob/main/CONTRIBUTING.md): fork, rama en tu copia y pull request contra `dev`. Lo de abajo describe cómo trabaja el mantenedor.

## Dos ramas, y solo dos

```mermaid
flowchart LR
  DEV["dev - trabajo en curso"]
  MAIN["main - lo publicado"]
  WIKI["wiki - una sola rama"]
  DEV -- "merge fast-forward cuando se pide" --> MAIN
  MAIN -. "la wiki enlaza blob/main" .-> WIKI
```

| Rama | Para qué | Qué no se hace |
|------|----------|----------------|
| `dev` | Recibe todo el trabajo: chuletas nuevas, correcciones, reorganizaciones | No se publica desde aquí; los enlaces externos no apuntan a `dev` |
| `main` | Lo que ya está revisado y es estable; la wiki y el README enlazan aquí | No se hacen commits directos; se llega por merge desde `dev` |

No existen ramas de característica, ni temporales, ni con prefijos de herramienta. Si una tarea necesita aislarse, se hace en `dev` con commits pequeños y se integra cuando está lista. Una rama extra en el remoto es un error a borrar, no una convención.

## Identidad de los commits

Autor y committer son siempre la misma persona:

```text
PEM <84480770+PedroEscribanoMendez@users.noreply.github.com>
```

Se fija una vez por clon:

```bash
git config user.name "PEM"
git config user.email "84480770+PedroEscribanoMendez@users.noreply.github.com"
```

No se añaden coautores, ni firmas de bots, ni líneas `Co-authored-by`. La identidad del commit identifica a quien responde del contenido, no a la herramienta con la que se escribió.

## Mensajes de commit

- En castellano, en infinitivo o imperativo corto: `Añadir chuleta de firewall Linux`, `Corregir enlaces a main en el glosario`.
- Un commit por cambio con sentido propio. Varias chuletas de la misma tanda pueden ir juntas; una corrección de enlaces va sola.
- El cuerpo solo cuando el porqué no se deduce del título.

## Ciclo habitual

1. `git switch dev` y `git pull --ff-only`.
2. Editar, revisar la vista previa Markdown y comprobar los enlaces.
3. `git add` de los ficheros tocados (no `git add -A` a ciegas) y `git commit`.
4. `git push origin dev`.
5. Cuando se pide el merge: `git switch main`, `git merge --ff-only dev`, `git push origin main`. Si no es fast-forward, primero se pone `dev` al día; no se crean commits de merge para tapar la diferencia.

## La wiki

La wiki es un repositorio aparte (`Biblioteca.wiki.git`) con una única rama. Se edita en local, se hace commit con la misma identidad y se publica con `push`. Todos sus enlaces al repositorio usan `blob/main`, de modo que lo que se lee desde la wiki siempre está publicado.

## Antes de empujar

| Comprobación | Cómo |
|--------------|------|
| Rama correcta | `git branch --show-current` devuelve `dev` (o `main` solo en el paso de merge) |
| Autoría | `git log -1 --format='%an <%ae>'` devuelve la identidad de PEM |
| Nada de más | `git status` limpio; `git diff --stat origin/dev` muestra solo lo que esperas |
| Enlaces | Cada ruta a `blob/main` existe de verdad en `main` |

## Relacionado

- [git-diario](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/git-diario.md) — los comandos, con stash y cómo deshacer.
- [CONTRIBUTING](https://github.com/P3M-ACTF/Biblioteca/blob/main/CONTRIBUTING.md) — cómo proponer cambios desde fuera.

[← Home](Home)
