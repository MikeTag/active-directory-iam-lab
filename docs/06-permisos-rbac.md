# 06 · Permisos por rol (RBAC)

## Objetivo
Comprobar que el modelo de grupos funciona: cada área accede solo a su carpeta, y los permisos se asignan **a los grupos**, no a las personas.

## Diseño
Carpeta compartida `\\DC01\Compartido` con una subcarpeta por área. El acceso se controla con dos capas:

| Capa | Dónde se configura | Qué se definió |
|---|---|---|
| Permisos de **compartición** | Propiedades → Compartir → Uso compartido avanzado | `Todos`: Control total |
| Permisos **NTFS** | Propiedades → Seguridad | Un grupo por carpeta con **Modificar**; `Administradores` y `SYSTEM` con Control total |

Cuando se combinan ambas capas, Windows aplica **el permiso más restrictivo**. Por eso la compartición se dejó abierta y la restricción real se hizo en NTFS.

| Carpeta | Grupo con acceso | Permiso |
|---|---|---|
| `C:\Compartido\Ventas` | GG-Ventas | Modificar |
| `C:\Compartido\TI` | GG-TI | Modificar |
| `C:\Compartido\RRHH` | GG-RRHH | Modificar |

## Configuración
**1. Compartir la carpeta** `Compartido` en DC01:

![Permisos de compartición: Todos con Control total](capturas/06-permisos-compartido.png)

**2. Permisos NTFS en cada subcarpeta.** En cada una se deshabilitó la herencia, se convirtieron los permisos heredados en explícitos, se quitó el grupo `Usuarios` y se agregó el grupo del área con Modificar:

![Pestaña Seguridad de Ventas, TI y RRHH](capturas/06-seguridad-subcarpetas.png)

Detalle de `TI`: el permiso del grupo no es heredado, y `Usuarios` ya no figura.

![Permisos avanzados de la carpeta TI](capturas/06-permisos-avanzados-ti.png)

## Pruebas desde PC01
**`aperez` (GG-Ventas) en Ventas: acceso permitido.** Pudo crear un archivo, y el propietario es `LAB\aperez`.

![aperez creó un archivo en Ventas](capturas/06-aperez-ventas.png)

**`aperez` en TI: acceso denegado.** Windows muestra el error de red por falta de permiso.

![Acceso denegado de aperez a la carpeta TI](capturas/06-aperez-ti-denegado.png)

**`mruiz` (GG-TI) en TI: acceso permitido.** Creó un archivo, y el propietario es `LAB\mruiz`.

![mruiz creó un archivo en TI](capturas/06-mruiz-ti.png)

El registro completo de pruebas está en [pruebas.md](../pruebas.md).

## Problemas encontrados

### La carpeta compartida no aparecía en "Red" desde PC01
**Síntoma:** al abrir "Red" en el Explorador, no se veían los equipos ni las carpetas compartidas.

**Causa:** en PC01 estaban desactivadas la detección de redes y el uso compartido de archivos.

**Solución:** activarlas desde el aviso que muestra Windows en "Red" y acceder a la ruta compartida.

**Lección:** que un recurso no aparezca en la lista no significa que los permisos estén mal. Acceder directamente por la ruta (`\\DC01\Compartido`) permite descartar problemas de detección.

## Aprendizajes
- Los permisos se asignan a **grupos**; las altas, cambios de área y bajas se resuelven moviendo a la persona de grupo.
- Quitar la herencia y el grupo `Usuarios` es lo que impide que cualquiera pueda entrar a todas las carpetas.
- La compartición y NTFS se combinan, y gana la más restrictiva.
- **Mejora posible:** cambiar `Todos` por `Usuarios autenticados` en la compartición.
