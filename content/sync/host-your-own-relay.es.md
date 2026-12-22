+++
title = "Aloja tu propio relay"
description = "Ejecuta el relay de sincronización entre pares en tu propia máquina, detrás de Caddy o Tailscale Funnel."
weight = 7
template = "page.html"

[extra]
+++

La sincronización entre pares conecta tus dispositivos de forma directa cuando la red lo permite. Cuando no existe un camino directo, por ejemplo detrás de dos routers estrictos, los dispositivos usan un relay: un ayudante pequeño que pasa tráfico cifrado entre ellos. Baluard incluye un relay por defecto para esto. También puedes ejecutar el tuyo, en hardware que controlas.

## Qué es el relay

El relay no toca la bóveda. No guarda nada, no tiene claves y no puede leer tu bóveda: reenvía marcos cifrados opacos entre exactamente dos dispositivos y los olvida. No lleva registros. Solo responde un endpoint de contadores (`GET /stats`) con totales como marcos reenviados o salas rechazadas, nunca detalles por cliente.

Un relay igual puede ver metadatos de conexión: quién se conecta, cuándo y el tamaño de los marcos. Tus dispositivos siguen siendo los únicos poseedores del contenido de la bóveda.

## La forma fácil: la app de escritorio

La app de escritorio puede alojar un relay con un interruptor. Abre **Ajustes -> Sincronización** y pulsa **Alojar relay para mis dispositivos**. El relay funciona mientras la app está abierta y escucha en `127.0.0.1:6010`. Pon tu proxy inverso delante de esa dirección para alcanzarlo desde fuera, como se muestra abajo.

## La forma por línea de comandos

El CLI trae el mismo relay:

```bash
baluard relay
```

Escucha en `127.0.0.1:6010` y muestra la dirección. Las opciones:

| Opción | Por defecto | Significado |
|--------|-------------|-------------|
| `--listen` | `127.0.0.1:6010` | Dirección a servir. HTTP plano; el TLS va en tu proxy. |
| `--max-rooms` | `256` | Pares de dispositivos simultáneos. |
| `--max-rooms-per-ip` | `4` | Salas que una dirección puede crear. |
| `--trust-proxy` | apagado | Cuenta salas por `X-Forwarded-For` en vez de la dirección del socket. Actívalo solo detrás de tu proxy, o un cliente podría falsear la contabilidad. |

El relay no necesita bóveda, desbloqueo ni daemon. Una máquina pequeña puede ejecutarlo 24/7.

## Ejecutarlo como servicio

Una unidad systemd de usuario mantiene el relay vivo entre reinicios. Guarda esto como `~/.config/systemd/user/baluard-relay.service`:

```ini
[Unit]
Description=Baluard peer-to-peer relay

[Service]
ExecStart=%h/.local/bin/baluard relay --listen 127.0.0.1:6010
Restart=on-failure

[Install]
WantedBy=default.target
```

Después: `systemctl --user enable --now baluard-relay`.

Una unidad de usuario arranca al iniciar sesión. Para una máquina sin pantalla que deba correr antes de tu inicio de sesión, ejecuta `loginctl enable-linger <tu-usuario>` una vez.

## Pon TLS delante

Los dispositivos se conectan con URLs WebSocket HTTPS, así que el relay necesita TLS delante. Dos configuraciones cubren la mayoría de los casos.

### Caddy

Caddy obtiene un certificado de Let's Encrypt por ti:

```
relay.example.com {
    reverse_proxy 127.0.0.1:6010
}
```

Apunta el sitio a la dirección de tu relay, recarga Caddy, y tus dispositivos pueden usar direcciones `wss://relay.example.com/p/...`.

Caddy fija `X-Forwarded-For` a la dirección del cliente, así que añade `--trust-proxy` al relay si los límites de salas por dirección te importan. Importa más de lo que parece: sin ello, todos los visitantes comparten la única dirección del proxy y su presupuesto de salas.

### Tailscale Funnel

Tailscale Funnel publica un servicio local en internet a través de tu tailnet, con certificados emitidos por Tailscale:

```bash
tailscale funnel 6010
```

Funnel añade `X-Forwarded-For`, así que añade `--trust-proxy` al relay si los límites de salas por dirección te importan.

Una nota que aplica a cualquier proxy delante: el proxy se convierte en un segundo poseedor de metadatos de conexión, junto al relay. Es inherente a publicar un servicio en internet, y ni el proxy ni el relay ven el contenido de la bóveda.

## Límites y códigos de cierre

El relay cierra las conexiones con códigos de cierre WebSocket, y cada cierre significa una cosa: el relay se negó o el par se fue. Tus dispositivos tratan cualquier cierre igual y muestran "dispositivo inalcanzable".

| Código | Significado |
|--------|-------------|
| 1008 | La sala ya tiene sus dos dispositivos, o se alcanzó un límite de salas. |
| 1002 | Llegó un marco de texto (no cifrado). |
| 1001 | El otro dispositivo se fue o dejó de responder. |
| 4001 | Sin tráfico durante 120 segundos, el par nunca se completó en 120 segundos, o la conexión se rompió. |
| 4002 | La sesión superó las 24 horas. |

Un marco sobre el límite de 64 KiB nunca recibe código de cierre: el decodificador WebSocket lo rechaza en el límite y la conexión simplemente termina. Los dispositivos lo tratan como cualquier otro cierre.

Las salas expiran solas. No hay panel de administración ni nada que limpiar.

Si prefieres no publicar los contadores, esconde `/stats` en tu proxy. Con Caddy, un matcher `@stats path /stats` que responda `403` antes del reverse proxy lo resuelve.
