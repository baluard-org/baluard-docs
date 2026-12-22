+++
title = "Gestión de dispositivos"
description = "Agrega una computadora o teléfono nuevo aprobándolo desde un dispositivo existente, revisa qué dispositivos han sincronizado y revoca equipos perdidos o robados."
weight = 13
template = "page.html"

[extra]
+++

Cada computadora o teléfono que sincroniza con tu bóveda de Baluard queda inscrito como un dispositivo con su propia clave. Puedes agregar un dispositivo nuevo en segundos desde otro dispositivo ya inscrito sin escribir tu frase de recuperación de 24 palabras, revisar tus dispositivos activos y revocar cualquiera que ya no uses o en el que no confíes.

## Ver tus dispositivos

- **Escritorio:** Abre **Ajustes -> Dispositivos**.
- **Móvil:** Abre **Ajustes -> Seguridad -> Administrar dispositivos**.

Cada entrada muestra:

- **Este dispositivo:** Marca la computadora o teléfono que estás usando ahora.
- **Última sincronización:** Muestra cuándo sincronizó por última vez cada dispositivo.
- **Estado:** Refleja la actividad reciente (**Activo**, **Inactivo**, **Antiguo** o **Dormido**).

## Agregar un dispositivo nuevo (recomendado, sin 24 palabras)

Cuando configuras Baluard en una segunda computadora o teléfono y ya tienes un dispositivo inscrito cerca:

1. Instala Baluard en el dispositivo nuevo, elige **Abrir una bóveda existente** (o **Abrir una bóveda en línea**) e inicia sesión en tu [proveedor de Git](@/sync/git-providers.es.md).
2. Ingresa tu **Contraseña maestra** y elige **Aprobar desde otro dispositivo (sin 24 palabras)** en escritorio o **Pedir aprobación a otro dispositivo** en móvil. El dispositivo nuevo muestra un **código de 8 caracteres**.
3. Abre Baluard en un dispositivo de escritorio o móvil que ya esté inscrito y desbloquea tu bóveda.
4. Ingresa el código de 8 caracteres y tu contraseña maestra en el aviso de aprobación pendiente y pulsa **Aprobar**.
5. El dispositivo nuevo termina la inscripción y se desbloquea automáticamente.

### Alternativa cuando no tienes otro dispositivo a mano

Si no tienes un dispositivo inscrito contigo (o si sincronizas solo mediante carpeta local o CLI), despliega **¿Tienes tu frase de recuperación de 24 palabras?** (o **Usar frase de recuperación de 24 palabras** en móvil) e ingresa tus 24 palabras para inscribir el dispositivo localmente.

## Revocar un dispositivo perdido o robado

Si pierdes, te roban o retiras una laptop o teléfono:

1. Abre **Ajustes -> Dispositivos** en escritorio (o **Ajustes -> Seguridad -> Administrar dispositivos** en móvil) en un dispositivo de confianza.
2. Haz clic en **Revocar** junto al dispositivo que quieres quitar y confirma. Baluard rota las claves de la bóveda para que el dispositivo revocado no pueda descifrar actualizaciones futuras.
3. **Rota las credenciales de Git:** Si la bóveda sincroniza por GitHub, GitLab, Bitbucket o Codeberg, abre la configuración del repositorio en ese proveedor y elimina la clave de despliegue o token personal (PAT) del dispositivo revocado, luego marca **Ya roté las credenciales de Git** en Baluard.

Si la revocación desde escritorio falla, los usuarios avanzados pueden ejecutar `baluard --direct device revoke <id>` desde la CLI.

## Conviene saber

- La aprobación remota de dispositivos exige tanto tu **contraseña maestra** como la confirmación desde un dispositivo **Owner** ya inscrito.
- Revocar un dispositivo impide que lea cambios futuros, pero cualquier dato que ya hubiera sincronizado mientras tenía acceso puede seguir en su disco local hasta que se borre. Si te robaron un dispositivo desbloqueado o con Desbloqueo rápido activo, cambia también tus contraseñas más críticas.
- En un **Espacio compartido**, los miembros existentes pueden inscribir sus propios dispositivos adicionales sin necesitar otra aprobación de un administrador.
