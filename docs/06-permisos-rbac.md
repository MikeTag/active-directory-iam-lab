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
Se probaron las **9 combinaciones** de usuario y carpeta (3 usuarios × 3 carpetas), accediendo por la ruta `\\DC01\Compartido`. Cada prueba se hizo desde PowerShell, con la sesión del usuario correspondiente, y se ejecutó `whoami` justo antes para que la propia captura muestre qué cuenta realizó la prueba.

Acceso permitido (se crea un archivo y se lista la carpeta):
```powershell
cls; whoami; New-Item "\\DC01\Compartido\<carpeta>\<archivo>.txt" -ItemType File | Out-Null; dir \\DC01\Compartido\<carpeta>
```
Acceso denegado:
```powershell
cls; whoami; dir \\DC01\Compartido\<carpeta>
```

**Resultado: las 9 pruebas coinciden con lo esperado.**

| Usuario | Ventas | TI | RRHH |
|---|---|---|---|
| aperez (GG-Ventas) | Permitido | Denegado | Denegado |
| mruiz (GG-TI) | Denegado | Permitido | Denegado |
| storres (GG-RRHH) | Denegado | Denegado | Permitido |

### aperez (Ventas)
![aperez en Ventas: permitido](capturas/06-aperez-ventas-permitido.png)
![aperez en TI: denegado](capturas/06-aperez-ti-denegado.png)
![aperez en RRHH: denegado](capturas/06-aperez-rrhh-denegado.png)

### mruiz (TI)
![mruiz en TI: permitido](capturas/06-mruiz-ti-permitido.png)
![mruiz en Ventas: denegado](capturas/06-mruiz-ventas-denegado.png)
![mruiz en RRHH: denegado](capturas/06-mruiz-rrhh-denegado.png)

### storres (RRHH)
![storres en RRHH: permitido](capturas/06-storres-rrhh-permitido.png)
![storres en Ventas: denegado](capturas/06-storres-ventas-denegado.png)
![storres en TI: denegado](capturas/06-storres-ti-denegado.png)

Los archivos de prueba de las primeras pruebas (hechas con el Explorador) se eliminaron y se repitió todo desde PowerShell. La tabla completa está en [pruebas.md](../pruebas.md).

## Problemas encontrados

### La carpeta compartida no aparecía en "Red" desde PC01
**Síntoma:** al abrir "Red" en el Explorador, Windows indicaba que la detección de redes y el uso compartido de archivos estaban desactivados, y no se listaba DC01.

**Causa:** esas funciones vienen desactivadas en las redes nuevas, y activarlas requiere permisos de administrador local. Con una cuenta de empleado (por ejemplo `aperez`), Windows pide una **elevación** con credenciales de administrador. Es el comportamiento esperado del principio de mínimo privilegio: un usuario estándar no puede cambiar la configuración de red del equipo.

**Solución adoptada:** los empleados no necesitan explorar "Red". Acceden directamente a la carpeta con su ruta:
- Win + R → `\\DC01\Compartido`
- o desde PowerShell: `dir \\DC01\Compartido`

Así no se activa nada ni se le da permisos de administrador a ningún usuario. Si la empresa quisiera que la lista de "Red" funcionara para todos, la opción correcta sería que un administrador lo configure una sola vez, o distribuirlo mediante una GPO, y no elevar a los empleados.

**Lección:** que un recurso no aparezca en la lista no significa que los permisos estén mal. La detección de redes es solo una comodidad de exploración; la ruta directa (`\\DC01\Compartido`) funciona sin ella, y permite descartar problemas de detección. Además, no se debe dar privilegios de administrador a un usuario para resolver un problema de comodidad.

## Aprendizajes
- Los permisos se asignan a **grupos**; las altas, cambios de área y bajas se resuelven moviendo a la persona de grupo.
- Quitar la herencia y el grupo `Usuarios` es lo que impide que cualquiera pueda entrar a todas las carpetas.
- La compartición y NTFS se combinan, y gana la más restrictiva.
- Un usuario estándar no puede cambiar la configuración de red del equipo (pide elevación), y no hace falta: se accede por la ruta directa.
- **Mejora posible:** cambiar `Todos` por `Usuarios autenticados` en la compartición.
