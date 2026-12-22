+++
title = "Extensión de navegador"
description = "Autocompleta accesos y copia códigos de verificación en Chrome o Firefox, con la app de Baluard en tu equipo o teléfono, o en un equipo prestado."
weight = 11
template = "page.html"

[extra]
+++

La extensión de navegador de Baluard funciona en **Chrome** (y navegadores basados en Chromium) o **Firefox** de tres maneras:

- **Usar con la app de Baluard en tu equipo (Recomendado):** Ideal para tu propio equipo. Se conecta con tu app local de Baluard para autocompletado completo, códigos de verificación, llaves de acceso, Espacios compartidos y guardar o actualizar accesos.
- **Usar con la app de Baluard en tu teléfono:** Empareja la extensión con Baluard en un teléfono Android si quieres autocompletado completo y llaves de acceso sin la app de escritorio. Cada solicitud pide aprobación en el teléfono.
- **Usar en un equipo prestado:** Se conecta directamente a tu bóveda en línea en **GitHub**, **GitLab**, **Bitbucket** o **Codeberg** para consultar y rellenar accesos sin instalar ninguna app de Baluard.

## Qué hace

- **Autocompletar accesos:** Muestra entradas que coinciden con el sitio actual en la ventana emergente de la barra y mediante un botón opcional de Baluard dentro de los campos. Las entradas solo se rellenan cuando haces clic en ellas, nunca automáticamente al cargar la página.
- **Códigos de verificación (2FA):** Copia códigos 2FA desde la ventana emergente, rellena un campo de código en línea o copia el código automáticamente justo después de rellenar un acceso.
- **Limpieza automática del portapapeles:** Las contraseñas, usuarios y códigos de verificación copiados desde la extensión se borran del portapapeles tras una espera configurable (1 minuto por defecto).
- **Llaves de acceso (con la app de Baluard en tu equipo o teléfono):** Responde a solicitudes de inicio de sesión y registro con llaves de acceso guardadas en tu bóveda. Consulta [Claves de acceso en tu navegador y apps](@/vault/passkeys.es.md).
- **Espacios compartidos (con la app de Baluard):** Las entradas de tu bóveda personal y de cualquier Espacio desbloqueado aparecen juntas. Si un Espacio está bloqueado, puedes pedir su desbloqueo directamente desde la ventana emergente.

El modo en equipo prestado (autónomo) es de solo lectura: no puede agregar, editar ni eliminar entradas, registrar o firmar con llaves de acceso ni abrir Espacios compartidos de equipo donde no seas Owner.

## Cómo configurarla

### Opción A: Usar con la app de Baluard (Recomendado)

1. **Instala la app de escritorio de Baluard.** El instalador de escritorio (y el AppImage en Linux en el primer inicio) registra automáticamente el puente nativo para Chrome, navegadores Chromium y Firefox.
2. **Instala la extensión de navegador** en Chrome o Firefox desde [baluard.app](https://baluard.app).
3. **Inicia el emparejamiento en la app de escritorio:** Abre Baluard, desbloquea tu bóveda, ve a **Ajustes -> Conectar navegador** y haz clic en **Agregar extensión de navegador**. La app muestra un **Código de emparejamiento** de 8 caracteres.
4. **Conecta desde el navegador:** Haz clic en el icono de Baluard en la barra del navegador, elige **Usar con la app de Baluard**, escribe el código de emparejamiento de 8 caracteres y haz clic en **Conectar con Baluard**.
5. **Aprueba la solicitud:** Vuelve a la app de escritorio de Baluard y haz clic en **Aprobar**.

Puedes ver los navegadores conectados o desconectar uno cuando quieras haciendo clic en **Revocar** en **Ajustes -> Conectar navegador**.

### Opción B: Emparejar con la app de Baluard en tu teléfono

Usa esto si quieres la extensión completa con llaves de acceso en un equipo que no tiene la app de escritorio.

1. **Instala la extensión de navegador** en Chrome o Firefox desde [baluard.app](https://baluard.app).
2. **Inicia el emparejamiento en la extensión:** Abre la ventana emergente, ve a **Ajustes -> Sincronización** y haz clic en **Emparejar un teléfono** en **Teléfono**. Se abre una pestaña de emparejamiento con un código QR.
3. **Escanea desde tu teléfono:** En tu teléfono Android, abre Baluard y ve a **Ajustes -> Sincronización -> Sincronización directa entre dispositivos**, luego toca **Escanear QR de emparejamiento** en **Navegadores emparejados**. Escanea el código. iOS aún no puede escanear el QR de emparejamiento; empareja la extensión con la app de escritorio o con un teléfono Android.
4. **Confirma el código:** Ambas pantallas muestran el mismo código de 12 dígitos. Confírmalo en ambos lados.
5. **Usa la extensión:** Las solicitudes van a tu teléfono para aprobación. Mantén Baluard abierto y desbloqueado en el teléfono mientras usas el navegador.

Puedes probar la conexión, quitar el emparejamiento o configurar URLs de relay personalizadas en **Ajustes -> Sincronización -> Teléfono** de la extensión.

### Opción C: Usar en un equipo prestado (sin instalar ninguna app de Baluard)

En un equipo prestado o restringido, puedes abrir tu bóveda directamente en el navegador sin llevar contigo tu frase de recuperación de 24 palabras. Con **GitHub**, tu app de escritorio o móvil puede aprobar de forma remota una sesión temporal en el navegador.

1. **Instala la extensión de navegador** en Chrome o Firefox desde [baluard.app](https://baluard.app).
2. **Elige el modo para equipo prestado:** Haz clic en el icono de Baluard en tu barra y selecciona **Usar en un equipo prestado**.
3. **Elige tu proveedor:** Selecciona **GitHub**, **GitLab**, **Bitbucket** o **Codeberg** (despliega **Avanzado (servidor personalizado)** solo si usas un servidor propio) y haz clic en **Continuar**.
4. **Inicia sesión:** Para **GitHub** o **GitLab**, haz clic en **Iniciar sesión con GitHub** / **Iniciar sesión con GitLab** e introduce el código corto en la pestaña que se abre. Los usuarios avanzados también pueden desplegar la opción de token para pegar un Personal Access Token de solo lectura (requerido en **Codeberg**). Para **Bitbucket**, pega un token API de Atlassian con formato `email:token`.
5. **Elige tu bóveda:** Selecciona tu repositorio de bóveda de la lista (los repositorios de bóveda muestran la insignia **Bóveda**), o despliega **Ingresar repositorio manualmente** para escribir `cuenta/repo` y la rama.
6. **Desbloquea tu bóveda:**
   - **Aprobar desde Escritorio / Móvil (GitHub, recomendado):** Ingresa tu **Contraseña maestra** y haz clic en **Solicitar aprobación**. El navegador muestra un **código de 8 caracteres**. Abre tu app de Baluard en escritorio o móvil, ingresa ese código y tu contraseña maestra en la solicitud de aprobación, y pulsa **Aprobar**. El navegador se desbloquea automáticamente para esta sesión sin tocar tu frase de 24 palabras.
   - **Usar tu frase de recuperación de 24 palabras (respaldo, o GitLab / Bitbucket / Codeberg):** Despliega la opción de frase de recuperación, escribe tus 24 palabras (y opcionalmente tu contraseña maestra) y haz clic en **Desbloquear bóveda**. Deja **Recordar esta bóveda en este navegador** sin marcar en equipos compartidos o prestados.

Puedes cambiar entre **Usar con la app de Baluard** y **Usar en un equipo prestado** en cualquier momento desde la ventana emergente o abriendo **Ajustes -> Mostrar guía de bienvenida** en la extensión. El emparejamiento con teléfono se gestiona en **Ajustes -> Sincronización -> Teléfono**.

## Cómo usarla

- **Rellenar desde la barra:** Haz clic en el icono de Baluard en la barra del navegador para ver los accesos que coinciden con el sitio actual. Haz clic en **Rellenar** o usa los botones de copiar usuario, contraseña o código de verificación.
- **Rellenar en línea:** Haz clic en el pequeño botón de Baluard dentro de un campo de usuario, contraseña o código de verificación y elige la entrada que quieres rellenar.
- **Administrar sesiones autónomas:** En el modo para equipo prestado, usa **Sincronizar** para descargar los últimos cambios desde tu proveedor, **Bloquear** para limpiar la bóveda de la memoria, **Agregar otra bóveda** para conectar otra cuenta u **Olvidar esta bóveda** para borrar una bóveda recordada del almacenamiento del navegador.
- **Ajustar preferencias de la extensión:** Abre el icono de engranaje en la ventana emergente para configurar:
  - **Autocompletar y códigos de verificación:** Activa o desactiva **Mostrar sugerencias en formularios de inicio** y **Copiar códigos de verificación al rellenar**.
  - **Portapapeles y llaves de acceso:** Configura **Limpiar portapapeles después de** (`10 segundos`, `30 segundos`, `1 minuto`, `2 minutos` o `Nunca`), activa **Ofrecer llaves de acceso** y usa **Hacer de Baluard el gestor predeterminado** para ocultar el aviso de contraseñas propio del navegador.
  - **Avanzado:** Despliega **Avanzado** para diagnósticos de llaves de acceso y **Mostrar guía de bienvenida** si quieres volver a ver las opciones iniciales.

Si el modo con la app de escritorio muestra **Bóveda bloqueada** o **Abre la app de Baluard**, abre y desbloquea la app de escritorio para seguir rellenando.

## Detalles técnicos (usuarios avanzados)

- **Modo con la app de escritorio:** La extensión actúa como cliente ligero y no guarda la contraseña maestra ni claves de la bóveda. Habla con el daemon local de Baluard mediante mensajería nativa (`baluard-nmh`). La coincidencia de origen es estricta (esquema, host y puerto deben coincidir) y el conteo en el icono se resuelve localmente por IPC.
- **Emparejamiento con teléfono:** La extensión se empareja con el teléfono a través del relay tether usando Noise XN para el emparejamiento y Noise NK para las sesiones. El QR lleva el código de emparejamiento, ambas pantallas confirman una cadena de autenticación corta de 12 dígitos, y cada solicitud pide consentimiento en el teléfono. La extensión guarda la semilla de identidad de emparejamiento, los pines de emparejamiento y la configuración de relays en el almacenamiento local del navegador.
- **Aprobación remota del navegador (GitHub):** Al elegir **Aprobar desde Escritorio / Móvil**, el navegador genera un par de claves efímero en memoria híbrido poscuántico (X-Wing) y publica una solicitud de un solo uso en la referencia de notas de GitHub (`refs/notes/baluard-msgs`). Tu app de escritorio o móvil verifica tanto tu contraseña maestra (KEK) como el código Crockford de 8 caracteres (Argon2id + HMAC-SHA256) antes de envolver una concesión temporal de solo lectura hacia la clave efímera del navegador. No se guarda ninguna clave de dispositivo reutilizable en Git, y cerrar o bloquear el navegador limpia la sesión de la memoria.
- **Bóvedas recordadas opcionales:** En un navegador personal donde marques **Recordar esta bóveda en este navegador** (flujo con frase de 24 palabras), la extensión cifra la frase y el token del proveedor en el almacenamiento local del navegador con AES-256-GCM bajo una clave Argon2id derivada de tu contraseña maestra y una sal aleatoria por bóveda.
