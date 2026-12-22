+++
title = "Compartir en familia"
description = "Una sola bóveda compartida del hogar para tutores, parejas e hijos, con visibilidad separada para lo compartido y lo privado."
weight = 1
template = "page.html"

[extra]
+++

Un **Espacio familiar** le da a tu hogar una sola bóveda compartida sin obligar a que todos vean todo. Las cuentas de streaming, contraseñas de Wi-Fi y servicios del hogar viven en un mismo lugar, mientras que los registros sensibles de los adultos quedan ocultos para los hijos.

**Atención: todos los integrantes de este Espacio necesitan una cuenta en el mismo proveedor de Git para esta bóveda.**

## Cómo configurar un Espacio familiar

Al instalar Baluard por primera vez en escritorio o móvil, la configuración inicial crea una **bóveda personal** de inmediato. No necesitas decidir sobre compartir en familia durante el primer inicio.

Cuando quieras empezar a compartir con tu hogar, abre **Configuración -> Espacio** en escritorio o móvil y elige una de dos opciones:

### 1. Crear un Espacio familiar nuevo (Recomendado)

Haz clic o toca **Crear Espacio Familiar** para iniciar una bóveda familiar separada y dedicada, junto a tu bóveda personal.

- Baluard crea el nuevo Espacio con una carpeta **Compartida** (`Shared`), un grupo **Guardianes** (`Guardians`) y su propio **Kit de recuperación del Espacio** de 24 palabras.
- Tu bóveda personal sigue siendo completamente privada para ti, y ambas bóvedas aparecen juntas en tu **vista unificada** al buscar y autocompletar.
- Guarda la frase de recuperación de 24 palabras y el Kit de recuperación del Espacio en un lugar físico seguro antes de invitar a nadie.

### 2. Convertir tu bóveda personal actual a Familia

Si ya guardaste accesos del hogar en tu bóveda personal y quieres compartir esa misma bóveda, elige **Convertir esta bóveda a Familia** en **Configuración -> Espacio**.

**Atención: convertir una bóveda personal a Familia es irreversible.**

- Activa el modo equipo, de modo que los futuros miembros no administradores solo verán las carpetas compartidas que se les asignen.
- Crea una carpeta **Compartida** (`Shared`) y el grupo **Guardianes** (`Guardians`), y habilita un **Kit de recuperación del Espacio** de 24 palabras (las bóvedas nuevas conservan su frase de recuperación existente; las bóvedas antiguas sin kit generan una nueva frase que se muestra una sola vez).
- Tus elementos actuales permanecen en la bóveda y se combinan en tu vista personal por defecto.
- Baluard te pide escribir `family` para confirmar antes de convertir.
- Los Espacios en pareja y los Espacios de organización no se pueden convertir a Familia.

En la línea de comandos, `baluard init --family` crea un Espacio familiar directamente, y `baluard space set-purpose family` lo configura en una bóveda vacía.

## Cómo se organiza un Espacio familiar

- **Tutores (Administradores):** Adultos que administran el Espacio, invitan o retiran miembros, aprueban la incorporación de nuevos miembros y pueden ver todas las carpetas, incluidas las exclusivas para tutores.
- **Hijos y otros miembros (Editores o Lectores):** Miembros que ven la carpeta **Compartida** (`Shared`) más cualquier carpeta propia creada para ellos, sin ver elementos exclusivos de tutores (como finanzas del hogar o accesos bancarios). A los hijos también se les puede activar la marca de **Menor**, que les impide reclamar la propiedad, tener rango de administrador o aprobar acciones de gobierno. Guarda la frase del kit de recuperación con los tutores.
- **Carpeta protegida `Shared`:** Se crea automáticamente para los accesos cotidianos del hogar, de modo que toda la familia tenga lo que necesita.

## Invitar familiares y uso diario

1. **Conecta la sincronización en el Espacio familiar:** Configura la sincronización con un repositorio privado en tu [proveedor de Git](@/sync/git-providers.es.md) (por ejemplo, GitHub, GitLab, Bitbucket o Codeberg) y agrega la cuenta de cada familiar a ese repositorio.
2. **Cada persona configura Baluard:** Cada integrante crea su propia bóveda personal en su dispositivo con su propia contraseña maestra y método de desbloqueo. No hace falta compartir ninguna contraseña maestra.
3. **Envía un código de invitación:** Genera un código corto en la configuración del Espacio. Cuando un familiar introduce el código en su dispositivo, su incorporación se aprueba automáticamente (o por un administrador si está activa la aprobación manual).
4. **Usa la vista unificada:** Una vez dentro, tu bóveda personal y tu Espacio familiar aparecen juntos en la búsqueda y el autocompletado, así que no hace falta cambiar de bóveda constantemente.

## Dispositivos perdidos y emergencias

- **Teléfono o tableta robados:** Un administrador puede revocar el dispositivo perdido, reemplazar el acceso del miembro y rotar las llaves de las carpetas afectadas para que ese dispositivo no pueda descifrar cambios futuros.
- **Kit de recuperación del Espacio:** Un Espacio familiar no tiene contraseña maestra compartida. En su lugar, el **Kit de recuperación del Espacio** genera una frase propia de 24 palabras para ese Espacio. Guárdala en un lugar físico seguro (igual que los documentos importantes de la familia): la recuperación de emergencia exige tanto esta frase del kit como acceso de lectura al repositorio Git del Espacio.
- **Renovación tras una salida:** Si un tutor sale del Espacio o es degradado, Baluard emite automáticamente un nuevo Kit de recuperación con otra frase de 24 palabras. La frase anterior deja de servir, así que los tutores deben anotar la nueva.

## Ten en cuenta

Los administradores pueden ver todo en el Espacio familiar, mientras que los demás miembros solo descifran las carpetas que se les asignaron. Recuerda que quien pudo ver una contraseña antes pudo haberla copiado; si alguien deja el hogar y no debe conservar acceso, cambia también las contraseñas de esas cuentas compartidas.
