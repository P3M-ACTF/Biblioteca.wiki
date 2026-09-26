# Permisos POSIX frente a NTFS

Esquema visual para situar bits POSIX, ACL extendidas y el modelo DACL/herencia de NTFS. El detalle operativo está en las chuletas del repo.

> [!NOTE]
> No hay un mapeo 1:1 perfecto: NTFS separa borrado, cambio de ACL y posesión de forma distinta a `rwx`.

## Esquema

```mermaid
flowchart TB
  subgraph POSIX["POSIX / Linux"]
    UGO["u / g / o + rwx"]
    OCT["Octal y simbólico"]
    SPEC["setuid / setgid / sticky"]
    ACLP["ACL POSIX getfacl/setfacl"]
    UGO --> OCT
    UGO --> SPEC
    UGO --> ACLP
  end

  subgraph NTFS["NTFS / Windows"]
    OWNER["Owner SID"]
    DACL["DACL: ACE Allow/Deny"]
    HER["Herencia OI/CI/IO"]
    IC["icacls / Seguridad avanzada"]
    OWNER --> DACL
    DACL --> HER
    DACL --> IC
  end

  POSIX -.->|análogo conceptual| NTFS
```

## Lectura rápida

| Idea | POSIX | NTFS |
|------|-------|------|
| Quién puede qué | tripletas + ACL named | ACE por principal |
| Excepción a un usuario | `setfacl -m u:…` | `icacls /grant` |
| Herencia | ACL `default:` en directorios | flags OI/CI en ACE |
| Bits especiales | setuid/setgid/sticky | no equivalentes directos |
| Inspección | `ls -l`, `getfacl`, `stat` | `icacls`, pestaña Seguridad |

## Chuletas

- [Permisos POSIX](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-posix.md)
- [Permisos NTFS](https://github.com/P3M-ACTF/Biblioteca/blob/main/Sistemas%20Operativos/chuletas/permisos-ntfs.md)

[← Home](Home)
