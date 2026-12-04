+++
title = "Extensión de navegador"
description = "Autocompleta accesos y copia códigos de verificación en Chrome o Firefox, conectada a tu app local de Baluard o directamente desde tu bóveda en Git."
weight = 11
template = "page.html"

[extra]
+++

La extensión de navegador de Baluard funciona en **Chrome** (y navegadores basados en Chromium) o **Firefox** en dos modos:

- **Con la app de escritorio de Baluard (recomendado):** Se conecta con tu app local para autocompletado completo, códigos de verificación, llaves de acceso, Espacios combinados y guardar o actualizar inicios de sesión.
- **Sin la app de escritorio (modo autónomo de solo lectura):** Se conecta directamente con tu bóveda cifrada en **GitHub**, **GitLab** o **Codeberg** para consultar accesos, autocompletar formularios y copiar códigos de verificación en un equipo prestado o restringido.

## Qué hace

- **Autocompletar accesos:** Muestra las entradas que coinciden con el sitio actual en la ventana emergente de la barra y mediante un botón opcional de Baluard dentro de los campos de acceso. Las entradas solo se rellenan cuando haces clic en ellas, nunca de forma automática al cargar la página.
- **Códigos de verificación (TOTP):** Copia códigos 2FA desde la ventana emergente, rellena un campo de código en la página o copia el código automáticamente justo después de rellenar un acceso.
- **Limpieza automática del portapapeles:** Las contraseñas, usuarios y códigos de verificación copiados desde la extensión se borran del portapapeles tras un tiempo configurable (1 minuto por defecto).
- **Llaves de acceso (modo app de escritorio):** Responde opcionalmente a las solicitudes de inicio de sesión y registro con llaves de acceso guardadas en tu bóveda. Consulta [Llaves de acceso en tu navegador](@/vault/passkeys.es.md) para más detalles.
- **Espacios combinados (modo app de escritorio):** Las entradas de tu bóveda personal y de cualquier Espacio desbloqueado aparecen juntas. Si un Espacio está bloqueado, puedes pedir su desbloqueo directamente desde la extensión.

El modo autónomo de solo lectura no permite agregar, editar ni eliminar entradas, registrar o usar llaves de acceso, ni abrir Espacios compartidos de equipo donde no seas Propietario.

## Cómo funciona

### Modo app de escritorio (predeterminado)

En este modo, la extensión es un cliente puente ligero que no guarda **ni tu contraseña maestra ni las claves de la bóveda**.

- **Puente local:** Tu navegador se comunica con el daemon local de Baluard a través de un host de mensajería nativa (`baluard-nmh`) instalado junto con la app de escritorio.
- **Coincidencia estricta de origen:** La extensión compara el origen exacto de la página (esquema, dominio y puerto) con las URLs guardadas en tus entradas. Un acceso guardado para `https://example.com` no se rellenará en `http://example.com` ni en otro puerto.
- **Comprobación privada de pestañas:** Para mostrar cuántas entradas coinciden en el icono de la barra, la extensión consulta la URL de la pestaña activa contra el daemon local por IPC local. Nada sale de tu dispositivo.
- **Requiere la app de escritorio:** Como todo el descifrado ocurre en la app de escritorio, este modo solo funciona mientras Baluard esté abierto y desbloqueado.

### Modo autónomo con Git (solo lectura y relleno)

En el modo autónomo, la extensión descarga los archivos cifrados de tu bóveda directamente desde tu proveedor Git por HTTPS y los descifra en el navegador usando el núcleo criptográfico de Baluard compilado en WebAssembly. No interviene ningún servidor de Baluard y el navegador nunca se registra como dispositivo de la bóveda.

- **Efímero por defecto:** Para desbloquear se pide tu frase de recuperación de 24 palabras (y opcionalmente tu contraseña maestra). Si dejas sin marcar **Recordar esta bóveda en este navegador**, no se guarda nada en disco y al bloquear o cerrar el navegador se borra la bóveda de la memoria.
- **Bóvedas recordadas (opcional):** En un navegador propio puedes marcar **Recordar esta bóveda en este navegador** (requiere tu contraseña maestra). La extensión cifra tu frase de recuperación y el token del proveedor en el almacenamiento local del navegador con AES-256-GCM bajo una clave derivada de tu contraseña maestra y una sal aleatoria por bóveda (Argon2id), para que en los siguientes desbloqueos solo necesites la contraseña maestra.
- **Múltiples bóvedas en un navegador:** Puedes recordar varias bóvedas (por ejemplo, distintos usuarios en un navegador compartido), cambiar entre ellas en la pantalla de desbloqueo o eliminar cualquiera con **Olvidar esta bóveda**.

## Cómo configurarla

### Opción A: Conectar con la app de escritorio de Baluard

1. **Instala la app de escritorio de Baluard.** El instalador de escritorio (y el AppImage de Linux en el primer inicio) registra automáticamente el host de mensajería nativa para Chrome, navegadores Chromium y Firefox.
2. **Instala la extensión de navegador** en Chrome o Firefox desde [baluard.app](https://baluard.app).
3. **Inicia el emparejamiento en la app de escritorio:** Abre Baluard, desbloquea tu bóveda, ve a **Ajustes -> Conexión del navegador** y haz clic en **Agregar extensión de navegador**. La app mostrará un **Código de emparejamiento** de 8 caracteres.
4. **Conecta desde el navegador:** Haz clic en el icono de Baluard en la barra del navegador, pulsa **Tengo Baluard instalado**, escribe el código de emparejamiento de 8 caracteres y haz clic en **Conectar a Baluard**.
5. **Aprueba la solicitud:** Vuelve a la app de escritorio de Baluard y haz clic en **Aprobar**.

Puedes ver los navegadores conectados o desconectar cualquiera en cualquier momento haciendo clic en **Revocar** dentro de **Ajustes -> Conexión del navegador**.

### Opción B: Usar sin la app de escritorio (modo autónomo con Git)

1. **Instala la extensión de navegador** en Chrome o Firefox desde [baluard.app](https://baluard.app).
2. **Elige el modo autónomo:** Haz clic en el icono de Baluard en la barra del navegador y pulsa **Usar sin la app (solo lectura y relleno)**.
3. **Paso 1: Elige tu proveedor.** Selecciona **GitHub**, **GitLab** o **Codeberg** (o abre **Avanzado (servidor personalizado)** para introducir una URL de API propia) y haz clic en **Continuar**.
4. **Paso 2: Inicia sesión.** En **GitHub** o **GitLab**, haz clic en **Iniciar sesión con GitHub** / **Iniciar sesión con GitLab** e introduce el código mostrado en la pestaña abierta, o pega un token de acceso personal de solo lectura. En **Codeberg**, pega un token de acceso de solo lectura.
5. **Paso 3: Elige tu bóveda.** Selecciona el repositorio de tu bóveda en la lista (los repositorios detectados muestran la etiqueta **Vault**), o usa **Introducir repositorio manualmente (Avanzado)** para escribir `cuenta/repositorio` y la rama.
6. **Paso 4: Desbloquea.** Introduce tu frase de recuperación de 24 palabras (y opcionalmente tu contraseña maestra). Deja sin marcar **Recordar esta bóveda en este navegador** en equipos compartidos o prestados y haz clic en **Desbloquear bóveda**.

Puedes cambiar entre el modo con app de escritorio y el modo autónomo en cualquier momento desde los botones de la ventana emergente o pulsando **Cambiar a la app de Baluard**.

## Cómo usarla

- **Rellenar desde la barra:** Haz clic en el icono de Baluard en la barra del navegador para ver los inicios de sesión que coinciden con el sitio actual. Haz clic en **Rellenar**, o usa los botones para copiar el usuario, la contraseña o el código de verificación.
- **Rellenar en la página:** Haz clic en el pequeño botón de Baluard dentro de un campo de usuario, contraseña o código de verificación y elige la entrada que quieras rellenar.
- **Gestionar sesiones autónomas:** En modo autónomo, usa **Sincronizar** para descargar los últimos cambios cifrados desde tu proveedor Git, **Bloquear** para limpiar la bóveda de la memoria, **Agregar otra bóveda** para conectar otra cuenta u **Olvidar esta bóveda** para borrar una bóveda guardada del navegador.
- **Ajustar la extensión:** Abre el icono de engranaje en la ventana de la extensión para configurar:
  - **Mostrar sugerencias en formularios:** Activa o desactiva el botón de Baluard en los campos del formulario.
  - **Copiar códigos de verificación al rellenar:** Copia automáticamente el código TOTP cuando rellenas un acceso.
  - **Limpiar el portapapeles después de:** Elige `10 segundos`, `30 segundos`, `1 minuto`, `2 minutos` o `Nunca`.
  - **Ofrecer llaves de acceso:** Activa o desactiva la intercepción de llaves de acceso en el navegador (modo app de escritorio).
  - **Usar Baluard como gestor de contraseñas predeterminado:** Desactiva el aviso del navegador para guardar contraseñas y deja que solo Baluard lo gestione.

Si el modo con app de escritorio muestra **Bóveda bloqueada** o **Abre la app de Baluard**, abre y desbloquea la app de escritorio para seguir rellenando.
