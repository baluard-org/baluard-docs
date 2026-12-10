+++
title = "Primer arranque en macOS"
description = "Baluard está firmado y notarizado, así que macOS lo abre directamente. Cómo verificar tu descarga y qué cambia con una copia antigua."
weight = 3
aliases = ["es/introduction/macos-gatekeeper", "es/introduction/install/macos-gatekeeper"]
template = "page.html"

[extra]
+++

## Baluard se abre normalmente

La aplicación de Baluard para macOS está firmada con un certificado Developer ID y notarizada por Apple. Notarizar significa que Apple examinó una copia de la aplicación buscando malware conocido y la aprobó. La descarga además lleva el ticket incrustado, así que la verificación funciona incluso sin conexión.

Instálala como cualquier aplicación de la App Store: descomprime la descarga, arrastra Baluard a Aplicaciones y haz doble clic. Arranca. Sin avisos, sin pasar por Ajustes, sin comandos de Terminal.

## Verifica la descarga

Verificar sigue siendo una buena práctica incluso con una aplicación notarizada. Cada release publica un archivo `SHA256SUMS`, y ese archivo está firmado con la clave minisign de Baluard.

Verifica el zip que descargaste contra él:

```bash
shasum -a 256 ~/Downloads/Baluard-macos-aarch64.zip
```

Compara la salida con la línea `Baluard-macos-aarch64.zip` del archivo `SHA256SUMS` de la misma página de la versión. Si coinciden, el archivo que tienes es el que publicamos. Los pasos manuales de minisign para verificar la lista están en [Instalación](@/install/installation.es.md), y funcionan igual en macOS.

Luego las reglas de siempre: descarga solo de las [releases de GitHub](https://github.com/baluard-org/baluard/releases/latest) o [baluard.app](https://baluard.app) oficiales, nunca de un espejo o un enlace que te envió alguien. Baluard es código abierto bajo GPL-3.0-or-later, así que el código que ejecutas es el código que puedes leer.

## Copias antiguas y descargas no oficiales

Un aviso de Gatekeeper sobre Baluard significa que la copia no es la oficial actual. Aparece cuando la descarga no vino de la página de releases, o cuando sigue instalada una copia de una versión publicada antes de la notarización. Instala la versión actual encima de la copia antigua, o descarga de nuevo desde las [releases de GitHub](https://github.com/baluard-org/baluard/releases/latest) y arrástrala a Aplicaciones. macOS recuerda tu elección por versión de la aplicación, así que con un Baluard notarizado en su sitio no hacen falta más pasos.
