+++
title = "Claves de acceso en tu navegador y apps"
description = "Inicia sesión en sitios con las claves de acceso guardadas en tu bóveda, a través de la extensión de navegador o del proveedor de AutoFill móvil."
weight = 8
template = "page.html"

aliases = ["es/introduction/vault/passkeys"]

[extra]
+++

Una clave de acceso (passkey) es una credencial de inicio de sesión que vive en tus dispositivos en lugar de una contraseña. Baluard guarda claves de acceso dentro de tus entradas de inicio de sesión, cifradas y sincronizadas como todo lo demás en tu bóveda. La extensión de navegador y el proveedor de AutoFill móvil te permiten usarlas en sitios web: cuando un sitio pide una clave de acceso, Baluard responde con una de tu bóveda.

Las claves de acceso son opcionales. Baluard funciona bien sin ellas, y los sitios que siguen usando contraseñas siguen funcionando como siempre.

## En la extensión de navegador

1. [Instala la extensión de navegador](https://baluard.app) y emparéjala con la app de escritorio o con la app en tu teléfono. La firma ocurre en la app, y el navegador nunca ve la clave privada.
2. Abre la ventana emergente de la extensión y ve a los ajustes.
3. Activa **Ofrecer claves de acceso**.

Mientras la opción está activa, el ícono de la barra de herramientas muestra una marca PK en los sitios donde Baluard puede responder solicitudes de claves de acceso.

La opción viene desactivada porque la extensión responde solicitudes de claves de acceso en todos los sitios que visitas mientras está activa. El interruptor es global, no por sitio: actívala solo si usas claves de acceso con Baluard.

Si la página de ajustes dice "Este navegador no puede ofrecer claves de acceso", a tu navegador le falta la API que Baluard necesita. Actualiza el navegador, o administra tus claves de acceso desde la vista de entrada en la app de escritorio.

## En tu teléfono

Las apps de Android e iOS pueden responder solicitudes de claves de acceso directamente mediante el proveedor de credenciales del sistema. Android también se empareja con la extensión de navegador para solicitudes de claves de acceso en una computadora.

- **Android:** Abre **Ajustes -> Autocompletado**, toca **Claves de acceso (iniciar sesión con claves guardadas)** y luego **Abrir** para seleccionar Baluard como proveedor de claves de acceso en los ajustes de Android. Las bóvedas protegidas por una llave de seguridad física no admiten autocompletado móvil.
- **iOS:** Abre **Ajustes -> Autocompletado**, toca **Abrir** y activa Baluard en **Rellenar automáticamente contraseñas y llaves de acceso**. La extensión de AutoFill atiende el inicio de sesión y registro con claves de acceso en iOS 17 o posterior.

## Cómo se siente un inicio de sesión

Cuando un sitio pide una clave de acceso, se abre una pequeña ventana de Baluard:

- **Iniciar sesión:** si tu bóveda tiene una clave de acceso para el sitio, Baluard pregunta cuál usar e inicia sesión.
- **Guardar una nueva:** si registras una clave de acceso nueva, Baluard ofrece guardarla en una entrada existente o en una nueva.
- **Ya guardada:** si el sitio ya tiene una clave de acceso en tu bóveda, Baluard te lo dice y ofrece usarla en su lugar.
- **Nada guardado:** si no tienes una clave de acceso para el sitio, Baluard te lo dice, y los métodos de inicio de sesión habituales del sitio siguen disponibles.

Si tu bóveda está bloqueada, Baluard te pide desbloquear la app primero y reintentar. En muchos sitios la clave de acceso también aparece como sugerencia en el campo de usuario, así que puedes elegirla sin salir del formulario.

Cuando Baluard no puede responder una solicitud, se aparta y el flujo de claves de acceso de tu propio navegador toma el control. Un sitio que exige una llave de seguridad física sigue funcionando.

## Límites que conviene conocer

- **Extensión de navegador:** Las claves de acceso funcionan en el navegador donde corre la extensión, emparejada con la app de escritorio o con la app en tu teléfono. El emparejamiento con teléfono pide consentimiento en el teléfono para cada solicitud de clave de acceso. El modo para equipo prestado es de solo lectura y no puede firmar con claves de acceso.
- **Importación desde Bitwarden:** La exportación JSON de Bitwarden incluye la clave privada de una passkey cuando la credencial la tiene, y Baluard la importa para que la passkey pueda firmar. Una passkey solo de metadatos queda de solo lectura y no puede firmar; regístrala de nuevo en el sitio.
- **La firma necesita la app:** Si la bóveda está bloqueada, los inicios de sesión con clave de acceso esperan un desbloqueo. Si la app de escritorio no está abierta y no hay un teléfono emparejado, Baluard se aparta y el flujo de claves de acceso de tu navegador responde en su lugar.
