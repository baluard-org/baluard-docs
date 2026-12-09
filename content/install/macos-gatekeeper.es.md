+++
title = "El aviso de Gatekeeper en macOS"
description = "Baluard está firmado y notarizado, así que Gatekeeper lo abre directamente. Qué hacer si aún ves un aviso."
weight = 3
aliases = ["es/introduction/macos-gatekeeper", "es/introduction/install/macos-gatekeeper"]
template = "page.html"

[extra]
+++

## Qué cambió

La aplicación de Baluard para macOS está firmada con un certificado Developer ID y notarizada por Apple. Notarizar significa que Apple examinó una copia de la aplicación buscando malware conocido y la aprobó. La descarga además lleva el ticket incrustado, así que la verificación funciona incluso sin conexión.

Esto significa que Gatekeeper abre Baluard como cualquier aplicación de la App Store: haz doble clic en la aplicación de Aplicaciones y arranca. Sin avisos, sin pasar por Ajustes, sin comandos de Terminal.

## Si aún ves un aviso

Un aviso de Gatekeeper con una descarga nueva de Baluard significa que el archivo no vino de la página oficial de releases. Descarga `Baluard-macos-aarch64.zip` desde las [releases de GitHub](https://github.com/baluard-org/baluard/releases/latest) o [baluard.app](https://baluard.app), descomprímelo y arrastra Baluard a Aplicaciones.

El aviso también puede aparecer si conservas la aplicación de una versión publicada antes de la notarización. Instala la versión actual encima, o borra la copia antigua y descarga de nuevo. macOS recuerda tu elección por versión de la aplicación, así que con un Baluard notarizado en su sitio no hacen falta más pasos.

## Verifica la descarga antes

Verificar sigue siendo una buena práctica incluso con una aplicación notarizada. Cada release publica un archivo `SHA256SUMS`, y ese archivo está firmado con la clave minisign de Baluard.

Verifica el zip que descargaste contra él:

```bash
shasum -a 256 ~/Downloads/Baluard-macos-aarch64.zip
```

Compara la salida con la línea `Baluard-macos-aarch64.zip` del archivo `SHA256SUMS` de la misma página de la versión. Si coinciden, el archivo que tienes es el que publicamos. Los pasos manuales de minisign para verificar la lista están en [Instalación](@/install/installation.es.md), y funcionan igual en macOS.

Luego las reglas de siempre: descarga solo de las [releases de GitHub](https://github.com/baluard-org/baluard/releases/latest) o [baluard.app](https://baluard.app) oficiales, nunca de un espejo o un enlace que te envió alguien. Baluard es código abierto bajo GPL-3.0-or-later, así que el código que ejecutas es el código que puedes leer.
