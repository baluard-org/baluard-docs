+++
title = "Cifrado y seguridad post-cuántica"
description = "Los algoritmos de cifrado que usa Baluard, cómo funciona la protección post-cuántica híbrida y qué llaves SSH conviene preferir."
weight = 17
template = "page.html"

[extra]
+++

Baluard cifra tu bóveda en tu dispositivo antes de sincronizar cualquier dato. Esta página explica los cifrados que protegen tus datos, cómo se defiende Baluard ante futuros computadores cuánticos y cómo elegir llaves SSH seguras.

## Cifrados de la bóveda y derivación de claves

La confidencialidad e integridad de la bóveda dependen de cifrado simétrico, derivación de claves resistente a memoria y primitivas modernas de curva elíptica y post-cuánticas:

- **Derivación de la contraseña maestra (Argon2id):** Tu contraseña maestra se estira con Argon2id usando constantes fijas de memoria e iteraciones por perfil para derivar una clave de cifrado de claves (KEK) de 256 bits. Esa KEK sella la clave privada de tu dispositivo.
- **Entradas, carpetas y adjuntos (AES-256-GCM):** Cada entrada, carpeta y adjunto se cifra con AES-256-GCM bajo su propia clave, usando un nonce aleatorio nuevo de 96 bits en cada escritura de datos de entrada. Los datos asociados vinculan cada texto cifrado con su propósito, versión de formato y nivel de relleno para que nadie pueda intercambiar bloques cifrados entre roles.
- **Clave raíz de la bóveda (512 bits):** Cada bóveda tiene una clave raíz aleatoria de 512 bits que la clave de tu dispositivo desenvuelve en memoria, bloqueada contra volcado a swap.
- **Sin RSA en la bóveda:** El cifrado de la bóveda, el envoltorio de claves y la firma de commits no usan RSA. RSA aparece solo en los bordes: al verificar certificados de atestación de llaves físicas FIDO y al servir llaves RSA importadas por el usuario en el agente SSH.

## Preparación post-cuántica

Los algoritmos simétricos con claves de 256 bits (AES-256-GCM y Argon2id) ya resisten las aceleraciones cuánticas conocidas. La superficie expuesta está en el intercambio de claves asimétrico y las firmas digitales, en especial frente a ataques de "cosechar ahora y descifrar después" sobre repositorios git cifrados guardados en proveedores remotos.

Baluard responde con criptografía híbrida, combinando un algoritmo clásico y uno post-cuántico de modo que ambos deben romperse para comprometer la bóveda:

- **Envoltorio híbrido de claves (`X25519MLKEM768` / X-Wing):** Los envoltorios de clave raíz por dispositivo, los envoltorios de miembros en Espacios compartidos, los kits de recuperación, el escrow y los sellos de bandeja de salida usan HPKE híbrido `X25519MLKEM768` (suite `0x0002`). Los clientes fallan cerrado ante suites desconocidas y nunca degradan en silencio un envoltorio híbrido a solo clásico.
- **Firmas duales en commits y registro (`Ed25519` + `ML-DSA-65`):** Los dispositivos publican claves de verificación `ML-DSA-65` en el registro firmado, y los commits de git llevan una segunda cabecera de firma `baluard-pqsig` junto con `Ed25519`. Cuando los dispositivos publican claves post-cuánticas, una política AND exige ambas firmas automáticamente tras una ventana de gracia de 90 días, protegida por un piso local irreversible.
- **Verificación del actualizador (`Minisign` + `ML-DSA-87`):** Las sumas de verificación de lanzamientos incluyen una firma `ML-DSA-87` separada junto a la firma `Ed25519` de Minisign.
- **Protección en tránsito:** Las conexiones HTTPS de la app de escritorio usan `rustls` con `aws-lc-rs` (`prefer-post-quantum`) y negocian `X25519MLKEM768` con proveedores compatibles como GitHub y GitLab. El HTTPS del CLI y `git2` usa OpenSSL 3.5 (`X25519MLKEM768`), y git sobre SSH hereda los valores por defecto de OpenSSH 10 (`mlkem768x25519-sha256`).

### Actualizar una bóveda existente

Antes de rotar una bóveda antigua hacia la época post-cuántica híbrida, actualiza Baluard en todos tus dispositivos inscritos para que los clientes antiguos no queden fuera por el piso de versión mínima. Luego ejecuta:

```bash
baluard device pq-upgrade
```

Si un dispositivo inscrito superó el período de gracia de 14 días sin actualizarse y quieres excluirlo durante la rotación, agrega `--remove-outdated`:

```bash
baluard device pq-upgrade --remove-outdated
```

La rotación vuelve a envolver el material actual de la bóveda bajo la suite híbrida y sella un marcador firmado de versión mínima de cliente.

### Límites conocidos y brechas residuales

- **Historial de git:** Los envoltorios clásicos ya confirmados en tu remoto git siguen en el historial. La rotación de época protege los envoltorios futuros; no reescribe ni limpia commits pasados.
- **Dispositivos pendientes y anclas TOFU:** Los dispositivos que aún no publican claves `ML-DSA-65`, así como las anclas iniciales de confianza al primer uso en la inscripción, siguen siendo solo `Ed25519` hasta que se re-atestigüen.
- **Almacenes por hardware:** Los chips TPM y Secure Enclave aún no pueden almacenar claves `ML-KEM`, por lo que los dispositivos sellados por hardware permanecen clásicos para sellar y firmar hasta que exista soporte de plataforma.
- **Llaves de acceso:** Las passkeys WebAuthn usan `ES256` (`P-256`) al ritmo del ecosistema FIDO y W3C.
- **Madurez de librerías:** Las implementaciones Rust de `ml-dsa` y `ml-kem` son más recientes que las primitivas clásicas; la construcción híbrida asegura que una falla en una mitad no rompa todo el envoltorio ni la firma.

## Promover llaves SSH seguras

El [agente SSH](@/sync/ssh-agent.es.md) de Baluard soporta llaves `Ed25519`, ECDSA (`P-256`, `P-384`, `P-521`), `RSA` importadas y llaves híbridas post-cuánticas `ssh-mldsa44-ed25519` de OpenSSH 10.6.

Para llaves nuevas y autenticación diaria, prefiere:

1. **`ssh-mldsa44-ed25519` (OpenSSH 10.6+):** Combina `ML-DSA-44` y `Ed25519` en una firma compuesta, protegiendo la autenticación SSH contra ataques clásicos y cuánticos cuando tu servidor y versión de OpenSSH lo soportan.
2. **`Ed25519`:** La recomendación estándar para llaves SSH clásicas. Corta, rápida y libre de los riesgos de factorización que afectan a RSA.

Evita generar llaves SSH `RSA` nuevas. Baluard mantiene soporte `RSA` en el agente solo por compatibilidad con llaves antiguas importadas, porque un avance clásico de factorización o un ataque cuántico de Shor expondría las llaves de cliente `RSA`.

Mantén estos hábitos al usar llaves SSH en Baluard:

- Deja apagado el interruptor local **Agente SSH** en equipos que no firman desde la bóveda, y deja apagado **Aprobar firmas automáticamente** para que cada solicitud muestre qué llave pide firmar.
- Marca solo las entradas que usas activamente con **Servir por agente SSH**, y fija la llave por host en `~/.ssh/config` con `IdentitiesOnly yes`.
- Guarda claves privadas sin frase de paso dentro de la bóveda cuando las sirvas por el agente, ya que la bóveda las cifra en reposo y el agente rechaza claves cifradas con frase de paso.
