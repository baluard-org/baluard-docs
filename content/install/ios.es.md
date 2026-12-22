+++
title = "App de iOS y AutoFill"
description = "Instala Baluard en iPhone o iPad, conecta tu bóveda y activa la extensión de AutoFill para contraseñas, llaves de acceso y códigos de un solo uso."
weight = 6
template = "page.html"

[extra]
+++

Baluard funciona de forma nativa en iPhone y iPad con cifrado local de la bóveda, desbloqueo biométrico, sincronización por git o carpeta, llaves de acceso y AutoFill en todo el sistema. Requiere iOS 17 o posterior. Los códigos de un solo uso en AutoFill requieren iOS 18 o posterior.

## Instalar en iOS

Instala Baluard desde la [App Store](https://apps.apple.com/app/baluard-password-manager/id6844615233).

## Conectar tu bóveda

Al abrir la app por primera vez, puedes crear una bóveda nueva o traer una existente a tu teléfono:

- **Bóveda en línea (GitHub, GitLab, Bitbucket o Codeberg):** Inicia sesión en tu proveedor para clonar tu bóveda, ingresa tu contraseña maestra y toca **Pedir aprobación a otro dispositivo** para completar la inscripción desde una computadora o teléfono ya inscrito. Si no tienes otro dispositivo cerca, usa la opción alternativa con la frase de recuperación de 24 palabras.
- **Más opciones (carpeta sincronizada, entre dispositivos o recuperación):** Toca **Más opciones** en la pantalla de bienvenida para emparejar con una carpeta sincronizada ([Sincronización con una carpeta](@/sync/folder-sync.es.md)), sincronizar directo con tus dispositivos inscritos ([Sincronización entre pares](@/sync/peer-to-peer-sync.es.md)) o recuperar con un kit de recuperación de 24 palabras.
- **Desbloqueo biométrico:** Después de desbloquear con tu contraseña maestra, Baluard ofrece activar el desbloqueo rápido biométrico para que los desbloqueos diarios usen Face ID o Touch ID.

## Configurar AutoFill en iOS

1. Abre Baluard y ve a **Ajustes -> Autocompletado**.
2. Toca **Abrir** para ir a los ajustes de AutoFill de iOS.
3. Activa Baluard en **Rellenar automáticamente contraseñas y llaves de acceso**. La ruta exacta depende de tu versión de iOS.

Con AutoFill activo, Baluard ofrece inicios de sesión, llaves de acceso y códigos de un solo uso en la barra de contraseñas del sistema y en las listas de credenciales. Cuando tu bóveda está bloqueada, tocar una sugerencia de Baluard pide primero el desbloqueo biométrico.

### Llaves de acceso en iOS

La extensión de AutoFill de Baluard atiende solicitudes de inicio de sesión y registro con llaves de acceso en iOS 17 o posterior. Consulta [Claves de acceso en tu navegador y apps](@/vault/passkeys.es.md) para el comportamiento en escritorio y móvil.

## Ajustes de sincronización en iOS

Abre **Ajustes -> Sincronización** para controlar cómo sincroniza tu teléfono con el repositorio remoto, la carpeta o los dispositivos emparejados:

- **Sincronizar al desbloquear la bóveda:** Hace pull y push cuando desbloqueas la bóveda.
- **Sincronizar después de cada cambio:** Sincroniza automáticamente después de agregar, editar o borrar una entrada.
- **Sincronizar al volver a la app:** Refresca la bóveda cuando vuelves a Baluard.
- **Sincronización en segundo plano:** Ejecuta sincronizaciones periódicas con tareas en segundo plano de iOS. Usa más batería, así que la mayoría puede dejarla apagada.
- **Sincronizar solo por Wi-Fi:** Omite las sincronizaciones automáticas con datos móviles. **Sincronizar ahora** manual sigue funcionando.
- **Sincronización directa entre pares:** Activa **Sincronización directa entre pares** para sincronizar con tus dispositivos inscritos sin cuenta en la nube.

> [!WARNING]
> Solo P2P no tiene respaldo fuera del dispositivo: si pierdes todos los dispositivos inscritos, pierdes la bóveda salvo que también la respaldes en Git o en una carpeta.

## Conviene saber

- **Sin llaves de seguridad físicas en iOS:** iOS no admite llaves de seguridad físicas FIDO2 para Baluard. Usa tu contraseña maestra, biometría y la frase de recuperación de 24 palabras.
- **Baluard Supporter en la App Store:** La versión de la App Store pone la sincronización automática en segundo plano, la sincronización P2P y las bóvedas compartidas detrás de la suscripción opcional Baluard Supporter (9,99 USD al año con 14 días de prueba gratis). Las bóvedas locales, los códigos TOTP y la sincronización git manual siguen siendo gratis. Las apps de escritorio y la CLI no tienen restricciones de funciones.
