+++
title = "La CLI"
description = "Instala y actualiza la CLI de Baluard, y recorre su primera vez: arranca el daemon, conecta un proveedor git, clona tu bóveda, inscribe la máquina y deja listo el agente SSH."
weight = 9
template = "page.html"
aliases = ["es/install/connect-existing-vault", "es/introduction/connect-existing-vault", "es/introduction/install/connect-existing-vault"]

[extra]
+++

La CLI de `baluard` maneja tu bóveda desde la terminal y comparte tus claves SSH con git y otras herramientas. Esta página instala la CLI y recorre su primera vez en una máquina nueva contra una bóveda que ya vive en un proveedor git.

Nota: si usas la app de escritorio o móvil, puedes aprobar un dispositivo nuevo desde otro dispositivo ya inscrito sin escribir tus 24 palabras (consulta [Gestión de dispositivos](@/vault/device-management.es.md)). Para este recorrido necesitas dos cosas antes de empezar: tu contraseña maestra y la frase de recuperación de 24 palabras de la bóveda.

## Instala la CLI

El script de instalación admite Linux (amd64) y macOS (Apple Silicon). También se publica un archivo manual para Windows. Un comando descarga, verifica e instala la CLI:

```bash
curl -fsSL https://baluard.app/install.sh | bash
```

El script instala `baluard` y `baluard-daemon` en `~/.local/bin`. Cuando la CLI ya vive en otro lugar de tu máquina, el script la actualiza donde está. Las descargas se verifican contra las sumas de la versión. Si un servicio de usuario de systemd `baluard-daemon` está corriendo, el script te pide reiniciarlo para que use el binario nuevo.

Para actualizar más adelante, corre el mismo comando otra vez. La CLI también puede actualizarse sola:

```bash
baluard self-update
```

Las instalaciones de la CLI anteriores a 0.18.0 deben correr el comando de instalación una vez antes de que `self-update` funcione: las instalaciones viejas apuntan a un nombre de archivo que ya no se publica.

Para fijar una versión concreta en lugar de la última:

```bash
curl -fsSL https://baluard.app/install.sh | bash -s -- 0.18.0
```

## Arranca el daemon

La CLI habla con un daemon en esta máquina. El daemon sirve las sesiones de bóveda y el endpoint del agente SSH. Arráncalo una vez:

```bash
baluard ssh serve
```

En Linux esto arranca una unidad transitoria de usuario de systemd para la sesión. En macOS y Windows arranca un proceso desligado que escribe su log en el directorio de estado de baluard. En Linux puedes hacer permanente el daemon con una unidad de usuario de systemd:

```bash
baluard ssh install
```

`baluard ssh install` es solo para Linux. Escribe y activa una unidad de usuario de systemd, arranca el daemon ahora y lo arranca en cada inicio. Para revertirlo, corre `baluard ssh uninstall`. En macOS y Windows no hay comando de instalación; abre la app de escritorio o corre `baluard ssh serve` cuando lo necesites. Puedes revisar el estado cuando quieras:

```bash
baluard ssh status
```

## Conecta tu proveedor git

La CLI lee la cuenta del proveedor desde una conexión única. La conexión usa tu navegador:

```bash
baluard provider connect github
```

Escribe el código corto que aparece en pantalla en github.com/login/device. Confirma con `baluard provider status github`. GitLab, Bitbucket y Codeberg también se conectan desde el navegador: GitLab muestra un código corto, mientras que Bitbucket y Codeberg aprueban en la pestaña que se abre.

## Clona tu bóveda

Lista las bóvedas que tu cuenta puede ver, y clona la que quieras:

```bash
baluard provider vault-repos github
baluard sync clone github owner/baluard-vault
```

Cambia `owner/baluard-vault` por el nombre del repositorio de la lista. Un repositorio de bóveda lleva una marca dentro, así que `vault-repos` lista solo bóvedas reales de Baluard, no todos los repositorios de la cuenta.

El clon aterriza en `~/.local/share/baluard/vaults/` con un nombre local, el slug. El slug es el nombre que usas en los flags `--vault` en esta máquina. Puede diferir del nombre del repositorio.

## Inscribe esta máquina

Un clon fresco no tiene clave para esta máquina, así que todavía no puede desbloquear. Inscríbela con la frase de recuperación:

```bash
baluard device enroll-with-phrase --vault baluard-vault
```

Escribe las 24 palabras cuando las pida, confirma, y escribe la contraseña maestra. La inscripción escribe una nueva clave de dispositivo y la sella con tu contraseña maestra. La bóveda en tus otros dispositivos no se toca, y nada reemplaza sus claves.

## Desbloquea y sincroniza

Desbloquea con tu contraseña maestra, y manda la inscripción al proveedor para que tus otros dispositivos vean esta máquina:

```bash
baluard unlock --vault baluard-vault
baluard sync push --vault baluard-vault
```

Sigue usando la misma forma de comando después de un desbloqueo: si desbloqueaste con `--vault`, pasa el mismo flag a los comandos que siguen, o desbloquea una vez sin el flag para trabajar contra la bóveda activa.

## Revisa la bóveda

```bash
baluard list --vault baluard-vault
baluard sync status --vault baluard-vault
```

`list` muestra tus entradas. `sync status` compara este clon con el proveedor y reporta cambios pendientes. Después de un desbloqueo, los mismos comandos suelen funcionar sin el flag también: la CLI guarda la sesión para comandos simples cuando el keyring del sistema está disponible. Pasar el flag siempre funciona.

## Deja listo el agente SSH

El daemon sirve las claves SSH de tu bóveda en un endpoint de agente. Las claves se comparten solo cuando tres cosas se cumplen: la bóveda está desbloqueada, el interruptor del agente SSH está activo en esta máquina, y la entrada de la clave tiene la marca "Compartir por el agente SSH". Las marcas se ponen en la app de escritorio, o las claves nuevas las aceptan desde la CLI con `--serve-via-agent`. Las marcas cambiadas en otro dispositivo llegan aquí con `baluard sync pull`.

Activa el interruptor para esta máquina (pide la contraseña maestra otra vez):

```bash
baluard ssh policy --enable
```

`baluard ssh policy` solo imprime el estado actual. Por defecto cada firma pide aprobación en la app de escritorio; agrega `--auto-approve` si quieres que git firme sin preguntar.

Muestra el endpoint en esta máquina:

```bash
baluard ssh status
```

Apunta OpenSSH para una sola shell (Linux):

```bash
export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/baluard/baluard-agent.sock"
```

O déjalo fijo para un host en `~/.ssh/config` (ruta de Linux):

```
Host github.com
    IdentityAgent /run/user/1000/baluard/baluard-agent.sock
    IdentitiesOnly yes
```

Cambia `1000` por tu id de usuario (`id -u`). En macOS, corre `baluard ssh status` y copia las líneas que imprime: la ruta es `~/Library/Application Support/baluard/baluard-agent.sock` y lleva comillas. Luego revisa que el agente liste tus claves:

```bash
ssh-add -l
```

Una lista vacía con la bóveda desbloqueada significa que el interruptor está apagado o falta marcar claves. `Could not open a connection` significa que el daemon está caído o la ruta del socket está mal: corre `baluard ssh status` y copia las líneas que imprime. La página del [agente SSH](@/sync/ssh-agent.es.md) cubre los casos de falla en detalle.

## Mantén el daemon corriendo

`baluard ssh serve` arranca el daemon para esta sesión. Tras un reinicio el daemon está caído hasta que algo lo arranque. En Linux corre `baluard ssh install` una vez para arrancarlo en cada inicio. En macOS y Windows abre la app de escritorio o corre `baluard ssh serve` cuando lo necesites.
