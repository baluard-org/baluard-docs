+++
title = "Sincronizar"
description = "Cómo viaja tu bóveda: git en almacenamiento que eliges, o entre pares directo entre dispositivos, y cómo elegir y proteger un proveedor."
weight = 3
sort_by = "weight"
template = "section.html"

[extra]
+++

Tu bóveda se sincroniza como un repositorio git. La copia puede vivir en almacenamiento que elijas: GitHub, GitLab, Bitbucket, Codeberg, tu propio servidor o una carpeta que otra herramienta respalda por ti; o tus dispositivos pueden sincronizar directamente entre ellos, entre pares. No hay cuenta de Baluard ni servidor central. Esta sección cubre cómo funciona la sincronización, cómo elegir un proveedor y cómo proteger la cuenta del proveedor.

1. [Sincronizar tu bóveda](@/sync/syncing-your-vault.es.md): cómo funciona git sync y qué puede ver tu proveedor.
2. [Sincronización entre pares (P2P)](@/sync/peer-to-peer-sync.es.md): sincroniza directamente entre tus dispositivos vinculados, sin proveedor; configuración, seguridad y límites.
3. [Sincronización por carpeta](@/sync/folder-sync.es.md): sincroniza a través de una carpeta que ya respaldas con Dropbox, Drive, iCloud Drive o Syncthing; sin cuenta.
4. [Elegir un proveedor de Git](@/sync/git-providers.es.md): GitHub, GitLab, Bitbucket, Codeberg o tu propio servidor; límites de tamaño, pros y contras.
5. [Autenticación de dos factores (2FA) y tu proveedor de Git](@/sync/provider-2fa.es.md): por qué la 2FA vive en el proveedor y no dentro de tu bóveda.
6. [El agente SSH](@/sync/ssh-agent.es.md): deja que la terminal y git firmen con las claves SSH de tu bóveda; configuración para Linux y macOS.
7. [Aloja tu propio relay](@/sync/host-your-own-relay.es.md): ejecuta el ayudante de sincronización entre pares en tu propia máquina, detrás de tu propio TLS.
