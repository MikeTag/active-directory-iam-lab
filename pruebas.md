# Pruebas de acceso

Cada prueba se hizo desde PC01, desde PowerShell, con la sesión del usuario indicado y accediendo por `\\DC01\Compartido`. Se ejecutó `whoami` antes de cada prueba para que la captura muestre la cuenta usada.

**Resultado: 9 pruebas, todas coinciden con lo esperado.**

| Usuario | Grupo | Recurso | Esperado | Obtenido | Evidencia |
|---|---|---|---|---|---|
| aperez | GG-Ventas | Ventas | Permitido | Permitido: creó `Prueba-aperez.txt` | [captura](docs/capturas/06-aperez-ventas-permitido.png) |
| aperez | GG-Ventas | TI | Denegado | Denegado (`UnauthorizedAccessException`) | [captura](docs/capturas/06-aperez-ti-denegado.png) |
| aperez | GG-Ventas | RRHH | Denegado | Denegado (`UnauthorizedAccessException`) | [captura](docs/capturas/06-aperez-rrhh-denegado.png) |
| mruiz | GG-TI | Ventas | Denegado | Denegado (`UnauthorizedAccessException`) | [captura](docs/capturas/06-mruiz-ventas-denegado.png) |
| mruiz | GG-TI | TI | Permitido | Permitido: creó `Prueba-mruiz.txt` | [captura](docs/capturas/06-mruiz-ti-permitido.png) |
| mruiz | GG-TI | RRHH | Denegado | Denegado (`UnauthorizedAccessException`) | [captura](docs/capturas/06-mruiz-rrhh-denegado.png) |
| storres | GG-RRHH | Ventas | Denegado | Denegado (`UnauthorizedAccessException`) | [captura](docs/capturas/06-storres-ventas-denegado.png) |
| storres | GG-RRHH | TI | Denegado | Denegado (`UnauthorizedAccessException`) | [captura](docs/capturas/06-storres-ti-denegado.png) |
| storres | GG-RRHH | RRHH | Permitido | Permitido: creó `Prueba-storres.txt` | [captura](docs/capturas/06-storres-rrhh-permitido.png) |

## Cómo leer la tabla
- **Esperado**: lo que dice el diseño de permisos (RBAC).
- **Obtenido**: lo que ocurrió al probar con ese usuario.
- Si no coincidieran, se documentaría la causa y la corrección.

Detalle del diseño y la configuración: [docs/06-permisos-rbac.md](docs/06-permisos-rbac.md).
