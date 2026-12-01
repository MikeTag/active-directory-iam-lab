# 05 · Cliente Windows unido al dominio

## Objetivo
Crear un equipo cliente (PC01), conectarlo a la red del laboratorio, unirlo al dominio `lab.local` e iniciar sesión con un usuario del dominio.

## 1. Máquina virtual PC01
Windows 11 Enterprise (evaluación) en VirtualBox, con un único adaptador de red conectado a la red interna `labnet`. No tiene NAT: solo se comunica con el controlador de dominio.

## 2. Red del cliente
IP fija en la red interna (`192.168.10.20` en este laboratorio), con el **DNS apuntando al controlador de dominio** (`192.168.10.10`). Sin ese DNS, el cliente no podría encontrar el dominio.

Comprobación desde PC01:

![ping y nslookup desde PC01 hacia DC01](capturas/05-ping-nslookup.png)

*El `ping` responde 4 de 4 paquetes y `nslookup lab.local` resuelve a `192.168.10.10`. Que el servidor aparezca como `UnKnown` es normal: no hay zona de búsqueda inversa y no afecta al funcionamiento.*

## 3. Unión al dominio
Configuración → Cuentas → Acceso a trabajo o escuela → Conectar → unir el dispositivo a un dominio local de Active Directory → `lab.local`. Se autenticó con la cuenta de administrador del dominio y se reinició el equipo.

Al terminar, Windows pregunta quién usará el equipo. Se asignó a `LAB\aperez` como **usuario estándar**, para que un empleado de Ventas no tenga permisos de administrador local (principio de mínimo privilegio).

![Asignación de LAB\aperez como usuario estándar](capturas/05-agregar-cuenta.png)

## 4. Inicio de sesión con un usuario del dominio
Tras reiniciar, se inició sesión como `LAB\aperez`. Es la primera vez que el perfil se crea en este equipo.

![Primer inicio de sesión de Ana Pérez](capturas/05-inicio-sesion-aperez.png)

## Verificación
`whoami` confirma que la sesión pertenece a un usuario del dominio:

![whoami devuelve lab\aperez](capturas/05-whoami.png)

### Verificación del mínimo privilegio
Para comprobar que `aperez` es realmente un usuario estándar, se listó el grupo local de administradores de PC01:

![Miembros del grupo local Administradores en PC01](capturas/05-administradores-locales.png)

`LAB\aperez` no figura entre los miembros. Solo aparecen la cuenta local `Administrador`, el grupo `LAB\Admins. del dominio` (se añade automáticamente al unir un equipo al dominio) y la cuenta local `PC01`.

## Problemas encontrados

### La unión al dominio rechazaba las credenciales
**Síntoma:** Windows respondía que la información de la cuenta no funcionó, aunque la contraseña era la correcta.

**Causa:** se usó el nombre `LAB\Administrator`. En un sistema en español la cuenta integrada se llama **Administrador**, así que `LAB\Administrator` no existe en este dominio.

**Solución:** autenticarse con `LAB\Administrador` (o `Administrador@lab.local`).

**Lección:** el nombre de las cuentas integradas depende del idioma del sistema operativo. Si una credencial correcta falla, conviene comprobar primero el nombre exacto de la cuenta (por ejemplo con `Get-ADUser -Filter *`) y la distribución del teclado.
