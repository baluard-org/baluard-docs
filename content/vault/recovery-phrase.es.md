+++
title = "Tu frase de recuperación de 24 palabras"
description = "Por qué importa tu frase de recuperación de 24 palabras, cómo protege tu bóveda y cómo guardarla de forma segura mientras uses la bóveda."
weight = 6
template = "page.html"
aliases = ["es/introduction/recovery-phrase", "es/introduction/vault/recovery-phrase"]

[extra]
+++

Escribe tus 24 palabras a mano en papel, guarda dos copias en dos lugares físicos distintos y nunca las almacenes en un dispositivo conectado.

Cuando creas una bóveda nueva en Baluard, la aplicación genera una **frase de recuperación de 24 palabras** (por ejemplo: *apple, river, lantern, ...*). Esas 24 palabras son la llave maestra de tu bóveda en caso de emergencia. Guárdalas en un lugar seguro mientras uses la bóveda.

## Por qué es tan importante

Baluard no tiene servidores centrales ni cuentas de usuario. Nadie en Baluard puede restablecer tu acceso ni recuperar tus datos por ti. En una instalación nueva, tu frase de 24 palabras vuelve a abrir la bóveda y te deja elegir una **nueva contraseña maestra** sin necesidad de la antigua. Consulta [Recuperar una bóveda sin tu contraseña](@/vault/recover-without-password.es.md) para ver el proceso paso a paso.

La frase abre la bóveda, pero no reemplaza la copia de la bóveda en sí. Seguirás necesitando la carpeta de la bóveda en tu dispositivo (clonada desde tu proveedor git o copiada desde un respaldo) para poder recuperar.

Si te roban la laptop, se rompe tu teléfono o olvidas tu contraseña maestra, tu frase de recuperación de 24 palabras es la única forma de volver a entrar. Sin ella, tus datos cifrados quedan bloqueados para siempre.

## Por qué la frase es una llave maestra

En el uso diario, tu bóveda está protegida por dos elementos:

1. **Tu contraseña maestra** (algo que sabes).
2. **La clave de tu dispositivo** (algo que guarda tu dispositivo autorizado).

Tu frase de recuperación de 24 palabras **no** es un segundo factor encima de tu contraseña. Es una llave maestra de repuesto que reemplaza tanto a tu contraseña como a la clave de tu dispositivo durante la recuperación. Cualquiera que consiga tu frase de 24 palabras junto con una copia de la carpeta de tu bóveda puede abrir tu bóveda y establecer una contraseña maestra nueva.

## Opciones de almacenamiento, de mejor a peor

Trata tu frase de 24 palabras como la escritura de tu casa o la llave de repuesto de una caja fuerte. Elige un medio que resista fuego, agua y décadas sin depender de software ni energía.

1. **Placa de metal grabada o estampada (máxima durabilidad):** Las placas de acero inoxidable o titanio resisten incendios domésticos, inundaciones y décadas de almacenamiento sin energía ni software. Graba o estampa la placa tú mismo; nunca compres placas pregrabadas ni envíes tus palabras a un tercero. Una sola placa sigue siendo un punto único de fallo, así que guarda una segunda placa en otro lugar o combínala con una copia en papel en otra ubicación.
2. **Papel escrito a mano en dos ubicaciones distintas (mejor equilibrio para la mayoría):** Escribe las 24 palabras a mano en papel libre de ácido con lápiz o tinta pigmentada de archivo. Guarda cada copia en un sobre impermeable con sello de seguridad. Conserva una copia en una caja fuerte ignífuga en casa y la segunda en otro lugar físico, como la casa de un familiar de confianza o una caja de seguridad bancaria.
3. **Memoria USB cifrada (solo como copia secundaria):** Usa una memoria USB únicamente como respaldo adicional al papel, nunca como tu única copia. La memoria flash sin energía puede perder datos tras pocos años sin corriente, y los controladores USB baratos pueden fallar sin aviso. Si usas una, cífrala y compruébala cada 2 o 3 años. Nunca guardes un archivo PDF o TXT sin cifrar en una memoria USB.
4. **Almacenamiento en la nube, apps de notas o fotos (no los uses):** Nunca guardes tus 24 palabras en iCloud, Google Drive, correo electrónico, chats, apps de notas ni capturas de pantalla. Las galerías del teléfono se sincronizan con la nube y ejecutan indexación automática de texto (OCR).

## Por qué guardar la frase en una app biométrica o en la nube no resuelve esto

Si guardas las 24 palabras en una app separada protegida con Face ID, Touch ID o sincronización en la nube para evitar el papel, ese enfoque falla por tres motivos:

- **Mismo dispositivo, mismo destino:** Una frase de recuperación existe para rescatarte cuando pierdes, te roban o se rompe tu dispositivo. Guardarla en el mismo teléfono o laptop que Baluard significa que perder un equipo destruye el acceso a ambos.
- **La biometría no es una llave de respaldo:** La biometría del sistema desbloquea un chip local y suele tener como respaldo el PIN o código del dispositivo. Cualquiera que conozca el PIN de tu teléfono a menudo puede abrir la app, y una llave biométrica ligada al hardware no puede transferirse a un teléfono nuevo tras una pérdida.
- **La paradoja del cifrado en la nube:** Si un archivo en la nube se cifra con una llave guardada en tu cuenta de Apple o Google, quien tome control de esa cuenta puede obtener tanto el archivo como la llave (salvo que uses respaldo cifrado de extremo a extremo con su propia llave de recuperación aparte). Si lo cifras con una contraseña nueva, vuelves a tener otra contraseña que puedes olvidar.

## Buenas prácticas a seguir

- **Escribe a mano en lugar de imprimir:** Las impresoras de red y las colas de impresión del sistema pueden guardar copias en caché. Si usas la opción de descarga TXT o PDF de Baluard, imprímela sin conexión, borra el archivo y vacía la papelera de inmediato. Nunca dejes ese archivo sin cifrar en Descargas, Escritorio o una carpeta sincronizada con la nube.
- **Escribe las palabras exactamente en inglés, en minúsculas y en orden:** Aunque uses Baluard en español, las palabras de recuperación siempre están en inglés. Completa la verificación **Demuestra que la escribiste** al crear la bóveda y vuelve a comparar tu copia escrita con la pantalla antes de sellarla.
- **Etiqueta cada copia con el nombre de la bóveda, sin la contraseña:** Cada bóveda tiene su propia frase de 24 palabras; los Espacios familiares y cualquier Espacio con kit de recuperación activado tienen una frase del Kit de recuperación del Espacio aparte. Anota el nombre de la bóveda en el papel o el sobre para no confundir frases, pero nunca escribas tu contraseña maestra en la misma hoja.
- **Usa dos copias completas, no las dividas 12 y 12:** Nunca escribas las palabras 1 a 12 en un sitio y las 13 a 24 en otro. Esa división simple tiene cero redundancia: si una mitad se pierde o se destruye, la recuperación es imposible para siempre. Guarda copias completas en dos lugares que controles o en los que confíes. Tener dos copias duplica los sitios donde alguien podría encontrarlas, y un sobre con sello de seguridad solo te avisa después de que lo abrieron.
- **Planifica para herederos sin entregar las palabras:** No entregues tu frase de 24 palabras a familiares como herencia. Usa [Contacto de confianza](@/vault/legacy-contact.es.md) para dar a alguien de confianza un kit de solo lectura que se abre únicamente si dejas de desbloquear tu bóveda.
- **Cuidado con las estafas:** Nadie de Baluard te pedirá nunca tus 24 palabras. Nunca las escribas en un sitio web, formulario, chat, asistente de IA o ticket de soporte.

## Si crees que tu frase se filtró

Si un sello de seguridad aparece roto, falta una copia o sospechas que alguien vio tus palabras:

1. Abre **Ajustes -> General y seguridad** y haz clic en **Reemplazar frase** en **Frase de recuperación** de inmediato. Las 24 palabras anteriores dejan de servir para futuras recuperaciones al instante.
2. Revisa tu lista en [Gestión de dispositivos](@/vault/device-management.es.md) y revoca cualquier dispositivo que no reconozcas. Reemplazar la frase no elimina automáticamente los dispositivos que ya estaban autorizados.
3. Cambia tu contraseña maestra si crees que también pudo quedar expuesta.
4. Escribe y guarda las nuevas 24 palabras siguiendo los pasos anteriores.

## Cuándo la vas a necesitar

No necesitas la frase de 24 palabras en el día a día: tus dispositivos se desbloquean con tu contraseña maestra. Solo la necesitarás cuando:

- Todos tus dispositivos autorizados se pierdan, se rompan o se borren al mismo tiempo.
- Hayas olvidado tu contraseña maestra y necesites recuperar tu bóveda en un dispositivo.
- Estés configurando un dispositivo nuevo sin tener otro ya autorizado cerca para aprobarlo (cuando la política de inscripción de tu bóveda permita recuperar con frase; consulta [Gestión de dispositivos](@/vault/device-management.es.md) para aprobar dispositivos).

Guárdala bien, mantenla fuera de internet y consérvala mientras uses la bóveda.
