# Pruebas de acceso

Cada prueba se hizo desde PC01, con la sesión del usuario indicado, accediendo por `\\DC01\Compartido`.

| Usuario | Grupo | Recurso | Acceso esperado | Acceso obtenido | Evidencia |
|---|---|---|---|---|---|
| aperez | GG-Ventas | Ventas | Permitido | Permitido: creó `Prueba1.txt` | [captura](docs/capturas/06-aperez-ventas.png) |
| aperez | GG-Ventas | TI | Denegado | Denegado | [captura](docs/capturas/06-aperez-ti-denegado.png) |
| mruiz | GG-TI | TI | Permitido | Permitido: creó `Prueba TI.txt` | [captura](docs/capturas/06-mruiz-ti.png) |
| aperez | GG-Ventas | RRHH | Denegado | Pendiente | |
| mruiz | GG-TI | Ventas | Denegado | Pendiente | |
| storres | GG-RRHH | RRHH | Permitido | Pendiente | |

## Cómo leer la tabla
- **Acceso esperado**: lo que dice el diseño de permisos (RBAC).
- **Acceso obtenido**: lo que ocurrió al probar con ese usuario.
- Si no coinciden, se documenta la causa y la corrección.

Detalle del diseño y la configuración: [docs/06-permisos-rbac.md](docs/06-permisos-rbac.md).
