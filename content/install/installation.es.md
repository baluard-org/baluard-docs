+++
title = "Instalación"
description = "Instala Baluard desde los repositorios de paquetes firmados o descargas directas."
weight = 1
template = "page.html"
aliases = ["es/introduction/installation", "es/introduction/install/installation"]

[extra]
+++

Baluard está en beta activa en escritorio (Linux, Windows y macOS), Android (Google Play y F-Droid), iOS (App Store) y extensiones de navegador (Chrome y Firefox). Consulta la [página de lanzamientos en GitHub](https://github.com/baluard-org/baluard/releases/latest) para ver la última versión.

## Primer inicio

Al abrir Baluard por primera vez, elige uno de dos caminos:

- **Crear una bóveda nueva:** Elige una contraseña maestra, guarda tu [frase de recuperación de 24 palabras](@/vault/recovery-phrase.es.md) sin conexión y, si quieres, conecta la sincronización en línea (GitHub, GitLab, Bitbucket o Codeberg) para mantener tu bóveda respaldada.
- **Abrir una bóveda en línea:** Inicia sesión en tu proveedor, elige tu bóveda y aprueba la computadora nueva desde un dispositivo ya inscrito (o usa tu frase de 24 palabras si no tienes otro dispositivo cerca). Consulta [Gestión de dispositivos](@/vault/device-management.es.md).

En **Más opciones** de la pantalla de bienvenida, puedes abrir una carpeta de bóveda que ya esté en tu disco. En la pantalla de inicio de sesión también puedes recuperar una bóveda con tu frase de 24 palabras, unirte a una bóveda compartida o abrir la carta de un kit de Contacto de confianza.

## Debian y Ubuntu (APT)

El repositorio apt usa el formato deb822 (predeterminado en Ubuntu 24.04+ y Debian 13+). La clave blindada se usa directamente, sin paso de dearmor:

```bash
sudo curl -fsSL -o /usr/share/keyrings/baluard-archive-keyring.asc https://packages.baluard.app/baluard-release.asc
curl -fsSL https://packages.baluard.app/baluard.sources | sudo tee /etc/apt/sources.list.d/baluard.sources
sudo apt update && sudo apt install baluard
```

## Fedora (DNF)

Fedora 41+ con dnf 5:

```bash
sudo dnf config-manager addrepo --from-repofile=https://packages.baluard.app/baluard.repo
sudo dnf install baluard
```

En RHEL y derivados (dnf 4), agrega el repositorio con:

```bash
sudo dnf config-manager --add-repo=https://packages.baluard.app/baluard.repo
```

## Arch Linux (pacman)

```bash
curl -s https://packages.baluard.app/baluard-release.asc | sudo pacman-key --add -
sudo pacman-key --lsign-key 223310EABF1AB6FEE6BDDF3E2A531D54E6D74804
sudo tee /etc/pacman.d/baluard.conf <<'EOF'
[baluard]
SigLevel = Required DatabaseOptional
Server = https://packages.baluard.app/arch/x86_64
EOF
grep -q baluard.conf /etc/pacman.conf || echo "Include = /etc/pacman.d/baluard.conf" | sudo tee -a /etc/pacman.conf
sudo pacman -Syu baluard
```

Pacman verifica las firmas de la base de datos y del paquete contra la clave de release importada antes de instalar.

## Descarga directa

Los artefactos firmados están en la [página de releases de GitHub](https://github.com/baluard-org/baluard/releases/latest): el AppImage para Linux, `Baluard-amd64-setup.exe` para Windows (más `Baluard-amd64-portable.zip` si prefieres una copia sin instalador) y `Baluard-arm64.dmg` para macOS (Apple Silicon; firmado y notarizado por Apple, así que se abre sin aviso de Gatekeeper; abre el DMG y arrastra Baluard a Aplicaciones).

En Windows, Defender SmartScreen muestra el aviso "Windows protegió tu PC" porque el instalador no está firmado. Consulta [El aviso de SmartScreen en Windows](@/install/windows-smartscreen.es.md).

En macOS la descarga está notarizada, así que el primer arranque no necesita pasos extra. Para verificar el dmg antes de abrirlo, compara `shasum -a 256 Baluard-arm64.dmg` con su línea del archivo `SHA256SUMS` de la misma página de la versión.

En Linux, el AppImage no necesita instalador, pero sí FUSE para arrancar, y no se agrega solo al menú de aplicaciones. Consulta [El AppImage de Linux](@/install/linux-appimage.es.md).

## Solo línea de comandos (mise)

La CLI se instala con [mise](https://mise.jdx.dev/) sin sudo ni repositorio de paquetes. Esto instala los comandos `baluard` y `baluard-daemon` desde los archivos de versión firmados de GitHub.

```bash
mise use -g github:baluard-org/baluard    # instalar
mise upgrade github:baluard-org/baluard   # actualizar
mise uninstall github:baluard-org/baluard # eliminar
```

Notas:

- Fijar una versión con `@x.y.z` no funciona. mise antepone `v` a las etiquetas de versión y Baluard usa etiquetas sin prefijo. Usa `mise upgrade` para moverte entre versiones.
- Las versiones recién publicadas permanecen ocultas tras la ventana de frescura de cadena de suministro de mise durante un tiempo antes de que `mise upgrade` las ofrezca.

## Solo línea de comandos (archivo zip manual)

Descarga el archivo y las sumas de verificación firmadas desde la [última versión](https://github.com/baluard-org/baluard/releases/latest). Los archivos de la CLI son `Baluard-cli-amd64.zip` (Linux x86_64), `Baluard-cli-darwin-arm64.zip` (macOS Apple Silicon) y `Baluard-cli-windows-x86_64.zip` (Windows x86_64). Cada uno lleva `baluard` y `baluard-daemon` juntos.

```bash
curl -LO https://github.com/baluard-org/baluard/releases/latest/download/Baluard-cli-amd64.zip
curl -LO https://github.com/baluard-org/baluard/releases/latest/download/updater.pub
curl -LO https://github.com/baluard-org/baluard/releases/latest/download/SHA256SUMS
curl -LO https://github.com/baluard-org/baluard/releases/latest/download/SHA256SUMS.sig
base64 -d SHA256SUMS.sig > SHA256SUMS.minisig
minisign -V -p updater.pub -x SHA256SUMS.minisig -m SHA256SUMS
sha256sum -c SHA256SUMS
```

`sha256sum -c` reporta líneas fallidas por los artefactos que no descargaste; la línea del archivo de la CLI debe pasar. Usa el nombre de archivo de tu plataforma (`Baluard-cli-amd64.zip`, `Baluard-cli-darwin-arm64.zip` o `Baluard-cli-windows-x86_64.zip`). Extráelo (`unzip Baluard-cli-amd64.zip`): `baluard` y `baluard-daemon` quedan juntos en la misma carpeta. Ponlos en tu `PATH`.

## Mantener la CLI al día

`baluard self-update` descarga la última versión, verifica las `SHA256SUMS` firmadas y reemplaza los binarios `baluard` y `baluard-daemon` en su lugar. Nunca retrocede de versión y se niega a tocar instalaciones gestionadas por mise (usa `mise upgrade` ahí).

La CLI también busca una versión nueva como máximo una vez cada 24 horas e imprime un aviso en stderr hasta que la CLI esté al día. Los scripts, CI y agentes quedan exentos. Configura `BALUARD_NO_UPDATE_CHECK=1` para desactivarlo.

## Verifica la clave de firma del repositorio

Los repositorios de paquetes están firmados. Antes de confiar en las importaciones del repositorio, verifica la huella de la clave de firma:

```
223310EA BF1A B6FE E6BD DF3E 2A53 1D54 E6D7 4804
```
