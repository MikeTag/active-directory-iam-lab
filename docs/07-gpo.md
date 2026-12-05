# 07 · Políticas de grupo (GPO)

## Objetivo
Aplicar reglas de forma centralizada con GPO y comprobar que su efecto depende de **dónde se vinculan**: una política a nivel de dominio afecta a todos, y una vinculada a una OU solo afecta a sus usuarios.

| GPO | Vinculada a | Efecto |
|---|---|---|
| Default Domain Policy | Dominio `lab.local` | Política de contraseñas y de bloqueo de cuentas para todos |
| GPO-Ventas-Bloquear-PanelControl | OU `Ventas` | Bloquea el Panel de control y Configuración solo a Ventas |

Herramientas: Administración de directivas de grupo (GPMC) y su editor, en DC01.

## GPO 1 · Política de contraseñas y bloqueo (dominio)
Se editó la **Default Domain Policy**, en Configuración del equipo → Directivas → Configuración de Windows → Configuración de seguridad → Directivas de cuenta.

| Directiva | Valor |
|---|---|
| Longitud mínima de la contraseña | 12 caracteres |
| Requisitos de complejidad | Habilitada |
| Vigencia máxima de la contraseña | 90 días |
| Vigencia mínima de la contraseña | 1 día |
| Historial de contraseñas | 5 contraseñas recordadas |
| Cifrado reversible | Deshabilitado |
| Umbral de bloqueo de cuenta | 5 intentos fallidos |
| Duración del bloqueo | 15 minutos |
| Restablecer el contador de bloqueo | 10 minutos |

![Directiva de contraseñas en el editor de GPO](capturas/07-politica-contrasenas.png)

![Directiva de bloqueo de cuenta](capturas/07-bloqueo-cuenta.png)

### Verificación
Después de `gpupdate /force`, el dominio devuelve los valores configurados:

![Get-ADDefaultDomainPasswordPolicy con los valores aplicados](capturas/07-verificacion-politica.png)

### Prueba: una contraseña que incumple la política es rechazada
Se intentó asignar a `aperez` una clave corta de laboratorio (7 caracteres, aunque con mayúscula, número y símbolo):

```powershell
Set-ADAccountPassword -Identity aperez -Reset -NewPassword (ConvertTo-SecureString "Corta1!" -AsPlainText -Force)
```

![Contraseña débil rechazada por la política del dominio](capturas/07-contrasena-debil-rechazada.png)

Active Directory responde que la contraseña no cumple los requisitos de historial, complejidad o longitud. Aquí falla por la **longitud mínima** de 12 caracteres.

## GPO 2 · Bloquear el Panel de control a Ventas (OU)
Se creó el GPO `GPO-Ventas-Bloquear-PanelControl` y se vinculó a la OU `Ventas`. Directiva configurada, en Configuración de usuario → Plantillas administrativas → Panel de control: **Prohibir el acceso a Configuración de PC y a Panel de control = Habilitada**.

![Directiva habilitada en el editor del GPO](capturas/07-gpo-ventas-editor.png)

En el árbol de GPMC se ve el GPO vinculado solo a `Ventas`, mientras que `TI` y `RRHH` no tienen ninguno:

![Árbol de GPMC con el GPO bajo la OU Ventas](capturas/07-gpmc-arbol.png)

## Pruebas desde PC01
Cada usuario cerró sesión y volvió a entrar para que se aplicara la política. Se revisó con:

```powershell
cls; whoami; gpupdate /force; gpresult /r /scope user
```

### aperez (Ventas): GPO aplicado y acceso bloqueado
`gpresult` muestra que la directiva se obtuvo de `DC01.lab.local`, que el usuario está en `OU=Ventas` y que se aplicó `GPO-Ventas-Bloquear-PanelControl`. También aparece como miembro de `GG-Ventas`.

![gpresult de aperez, parte 1](capturas/07-gpresult-aperez-1.png)

![gpresult de aperez: GPO aplicado y grupos](capturas/07-gpresult-aperez-2.png)

Al intentar abrir el Panel de control, Windows lo cancela por las restricciones del equipo:

![Aviso de restricciones al abrir el Panel de control](capturas/07-aperez-restricciones.png)

### mruiz (TI): sin GPO y sin bloqueo
Marta está en `OU=TI`, y `gpresult` indica que no se aplicó ningún GPO de usuario (`n/a`). Su Panel de control abre con normalidad.

![gpresult de mruiz sin GPO aplicados](capturas/07-gpresult-mruiz.png)

![Panel de control abierto por mruiz](capturas/07-mruiz-panel-control.png)

### Resultado
| Usuario | OU | GPO de usuario aplicado | Panel de control |
|---|---|---|---|
| aperez | Ventas | GPO-Ventas-Bloquear-PanelControl | Bloqueado |
| mruiz | TI | Ninguno | Abre con normalidad |

## Qué demuestra
- La misma herramienta produce efectos distintos según el **alcance** del vínculo (dominio u OU).
- Organizar a los usuarios en OUs hace posible aplicar reglas a un área sin tocar a las demás.
- La política de contraseñas se verificó de dos formas: leyendo la configuración y probando que una clave inválida se rechaza.

## Observaciones
- En las capturas de `gpresult` el equipo aparece como `DESKTOP-R4O8O4K`. `PC01` es el nombre de la máquina virtual en VirtualBox; el nombre que Windows tiene dentro del sistema es el que muestra la captura. No afecta al laboratorio.
- La política de contraseñas se aplicó editando la **Default Domain Policy**, lo más directo para un laboratorio.

## Mejoras posibles
- Crear un GPO propio para la política de contraseñas, en lugar de modificar la Default Domain Policy, para poder revertirlo con facilidad.
- Distribuir por GPO la activación de la detección de redes para equipos, en vez de elevar a los empleados (ver el doc 06).
- Aplicar más reglas por OU, como bloqueo de unidades USB o fondo de pantalla corporativo.
