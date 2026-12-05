# Active Directory IAM Lab: gestión de identidades y accesos con Windows Server

Laboratorio local con un dominio de Windows Server para practicar la gestión de identidades y accesos (IAM): usuarios, grupos, permisos por rol (RBAC) y políticas de grupo. Está documentado paso a paso para que cualquiera pueda repetirlo.

![Windows Server](https://img.shields.io/badge/Windows%20Server-Active%20Directory-0078D4?style=flat)
![VirtualBox](https://img.shields.io/badge/VirtualBox-laboratorio%20local-183A61?style=flat)
![PowerShell](https://img.shields.io/badge/PowerShell-automatizaci%C3%B3n-5391FE?style=flat)
![Estado](https://img.shields.io/badge/estado-completado-2EA043?style=flat)

## Resumen del laboratorio
| Fase | Qué hice | Qué demuestra | Detalle |
|---|---|---|---|
| 1-2 | Entorno aislado con VirtualBox y Windows Server | Laboratorio seguro y reproducible | [Fase 1](docs/01-preparacion.md) · [Fase 2](docs/02-windows-server.md) |
| 3 | Dominio `lab.local` con AD DS, DNS e IP fija | Servicio de directorio | [Fase 3](docs/03-nombre-ip-dominio.md) |
| 4 | OUs, grupos y usuarios por área | Gestión de identidades y grupos | [Fase 4](docs/04-ou-grupos-usuarios.md) |
| 5 | Equipo cliente unido al dominio, con usuario estándar | Autenticación centralizada y mínimo privilegio | [Fase 5](docs/05-cliente-y-dominio.md) |
| 6 | Permisos NTFS por grupo y 9 pruebas de acceso | Control de acceso por roles (RBAC) | [Fase 6](docs/06-permisos-rbac.md) · [Pruebas](pruebas.md) |
| 7 | GPO de contraseñas, bloqueo de cuentas y restricción por OU | Políticas de seguridad centralizadas | [Fase 7](docs/07-gpo.md) |

## Índice
- [Resumen del laboratorio](#resumen-del-laboratorio)
- [Objetivo](#objetivo)
- [Arquitectura](#arquitectura)
- [Requisitos](#requisitos)
- [Guía paso a paso](#guía-paso-a-paso)
- [Resultados](#resultados)
- [Lo que aprendí](#lo-que-aprendí)
- [Limitaciones](#limitaciones)
- [Próximos pasos](#próximos-pasos)
- [Nota sobre el uso de IA](#nota-sobre-el-uso-de-ia)
- [Autor](#autor)

## Objetivo
Entender cómo funciona la gestión de identidades en una empresa: crear identidades, agruparlas, asignar permisos a los grupos (y no a las personas) y comprobar que se cumple el principio de **privilegios mínimos**.

## Arquitectura
```mermaid
flowchart LR
  subgraph VirtualBox
    DC01["DC01 · Windows Server<br/>AD DS + DNS<br/>192.168.10.10"]
    PC01["PC01 · Windows cliente<br/>192.168.10.20"]
  end
  DC01 <-->|"red interna labnet"| PC01
  DC01 -->|"NAT"| Internet
```

| Elemento | Valor |
|---|---|
| Dominio | `lab.local` |
| Controlador de dominio | DC01 |
| Cliente | PC01 |
| Red interna | `labnet` (192.168.10.0/24) |

## Requisitos
- 8 GB de RAM como mínimo (16 GB recomendado) y unos 80 GB de disco libres.
- VirtualBox.
- ISOs de evaluación de Windows Server y de un Windows cliente, desde el Microsoft Evaluation Center.

## Guía paso a paso
1. [Preparación y máquinas virtuales](docs/01-preparacion.md)
2. [Instalación de Windows Server](docs/02-windows-server.md)
3. [Nombre, IP y dominio](docs/03-nombre-ip-dominio.md)
4. [OUs, grupos y usuarios](docs/04-ou-grupos-usuarios.md)
5. [Cliente y unión al dominio](docs/05-cliente-y-dominio.md)
6. [Permisos por rol (RBAC)](docs/06-permisos-rbac.md)
7. [Políticas de grupo (GPO)](docs/07-gpo.md)

## Resultados
Las pruebas de acceso se registran en [pruebas.md](pruebas.md).

## Lo que aprendí
- Aprendí el uso básico de Active Directory: crear el dominio y administrarlo desde las herramientas de Windows Server.
- Aprendí a crear grupos y usuarios, y a dar permisos a los grupos sobre una carpeta compartida.
- Configuré cuentas y restricciones con políticas de grupo: la política de contraseñas del dominio y el bloqueo del Panel de control para el área de Ventas.
- Lo que más se me dificultó fue el DNS: el servidor tenía registradas dos direcciones y tuve que dejar solo la necesaria. El detalle está en la [fase 3](docs/03-nombre-ip-dominio.md).

## Limitaciones
- Es un laboratorio con datos y usuarios ficticios, no un entorno de producción.
- Usa versiones de evaluación de Windows (180 días).
- Las contraseñas y configuraciones son solo para pruebas.

## Próximos pasos
- Mini proyecto IAM: ciclo de vida de un usuario (ingreso, cambio de rol y salida) con PowerShell.
- Práctica equivalente en Microsoft Entra ID.
- Preparación del examen SC-900.

## Nota sobre el uso de IA
Usé herramientas de inteligencia artificial como apoyo para aprender, resolver dudas y documentar. Ejecuté y verifiqué cada paso en mi propio laboratorio.

## Autor
**Michael Lopez Arenas** · Estudiante de Ingeniería de Sistemas · [LinkedIn](https://www.linkedin.com/in/michael-felipe-lopez/)
