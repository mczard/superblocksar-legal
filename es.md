---
title: Política de privacidad - Super Blocks AR
lang: es
---

[English](./) · [Polski](pl.html)

# Política de privacidad

**Super Blocks AR** (paquete `com.superblocks.ar`), un juego para Meta Quest 3 y Meta Quest 3S
Fecha de entrada en vigor: 2026-12-27

## 1. Quiénes somos
La aplicación la publica **Dantek Solutions Mateusz Czardybon** (desarrollador: Mateusz Czardybon), responsable del tratamiento, en adelante "nosotros".
Contacto para cuestiones de privacidad y solicitudes de eliminación de datos: **mateusz.czardybon@gmail.com**

Esta política se refiere a la aplicación Super Blocks AR en Meta Quest, no a un sitio web.

## 2. Resumen
- **La aplicación recopila y trata datos de usuario de tu cuenta de Meta** mediante las funciones de la plataforma Meta Horizon **User ID** (ID de usuario) y **User Profile** (perfil de usuario), además de **Friends** (amigos), únicamente para las tablas de clasificación en línea y los logros. La sección 3 indica exactamente qué datos se recopilan y cómo se usan.
- La aplicación también trata datos del escaneo de la habitación, del seguimiento de manos y de la posición de la cabeza y los mandos, solo en el visor, para que el juego funcione (sección 4).
- Sin anuncios, sin analítica, sin rastreo, sin cuentas de usuario propias y sin servidor propio. No vendemos ni compartimos datos de usuario.
- **Puedes solicitar la eliminación de tus datos** por correo electrónico en cualquier momento (sección 7).

## 3. Datos recopilados mediante funciones de la plataforma Meta Horizon
La aplicación usa el Meta Platform SDK con la cuenta de Meta con la que has iniciado sesión en el visor. A través de él, la aplicación recopila y trata los siguientes datos de usuario.

### 3.1 ID de usuario (función de plataforma USER_ID)
- **Datos recopilados:** tu ID de usuario de Meta Horizon (un identificador numérico de cuenta) y los ID de usuario de los demás jugadores que aparecen en una tabla de clasificación que abras.
- **Cómo se usan:**
  - para identificarte como el mismo jugador entre sesiones, de modo que tu puntuación quede registrada en tu cuenta de Meta;
  - para registrar y leer tus logros en tu cuenta de Meta;
  - para encontrar y resaltar tu propia fila y posición en la pantalla de Puntuaciones.
- **No se usan para:** publicidad, analítica, elaboración de perfiles ni ningún otro fin distinto de las tablas de clasificación y los logros.

### 3.2 Perfil de usuario (función de plataforma USER_PROFILE)
- **Datos recopilados:** tu nombre de usuario de Meta Horizon (nombre visible) y los nombres de usuario de los demás jugadores que aparecen en una tabla de clasificación que abras. La función también permite acceder a la foto de perfil; **la aplicación no solicita, descarga ni muestra fotos de perfil.**
- **Cómo se usan:** para mostrar los nombres de los jugadores junto a las posiciones y puntuaciones en la pantalla de Puntuaciones.
- **No se usan para:** publicidad, analítica, elaboración de perfiles ni ningún otro fin distinto de mostrar la tabla de clasificación.

### 3.3 Amigos (función de plataforma FRIENDS)
- **Datos recopilados:** cuáles de los jugadores de una tabla de clasificación son tus amigos de Meta (su ID de usuario, nombre de usuario, puntuación y posición).
- **Cómo se usan:** la vista "Amigos" de la tabla de clasificación y el icono de amigo en la pantalla de Puntuaciones.

### 3.4 Datos que la aplicación envía a Meta
- **Puntuación:** al terminar una ronda (no en el modo Zen), tu puntuación y el nombre de la tabla, que es solo la dificultad (`sb_spokojny`, `sb_normalny`, `sb_szybki`). Meta la registra con tu ID de usuario para clasificarla frente a la de otros jugadores.
- **Logros desbloqueados:** el nombre de un logro cuando lo consigues (por ejemplo "termina 50 rondas en la mesa"); la aplicación también lee qué logros has desbloqueado.

No se envía nada más: ni datos del escaneo de la habitación, de la cámara, del seguimiento de manos o de cabeza, de ubicación ni del dispositivo.

### 3.5 Dónde se guardan estos datos
El Meta Platform SDK integrado en la aplicación intercambia estos datos con los servidores de Meta. Meta guarda las entradas de las tablas de clasificación y los logros en tu cuenta de Meta. Los ID de usuario, nombres de usuario y datos de amigos que recibe la aplicación se mantienen solo en la memoria del visor mientras la pantalla de Puntuaciones está abierta; no los guardamos ni los copiamos a ningún servidor ni base de datos nuestros. Si no tienes conexión, una puntuación o un logro pendiente espera en una cola privada en el visor (solo contiene la puntuación, el nombre de la tabla o el nombre del logro, sin ID de usuario) y se envía más tarde.

Base jurídica (RGPD, cuando se aplica): la prestación del servicio que has solicitado (art. 6.1.b). Puedes evitar enviar una puntuación jugando en modo Zen, que no envía nada a la tabla de clasificación.

## 4. Datos tratados solo en tu visor
| Datos | Para qué se usan | Se guardan | Salen del dispositivo |
|---|---|---|---|
| Datos del escaneo de la habitación (escena): mesas, suelo, paredes, techo | Se leen solo en los modos de realidad aumentada, con tu permiso, para colocar el tablero sobre una superficie y, en el modo suelo, para que los cubos que caen reboten en tu habitación | Solo la posición del tablero que elegiste, como anclaje espacial que guarda el sistema en el visor | No |
| Seguimiento de manos (opcional) | Leer gestos del pulgar para controlar el juego con las manos | No (solo memoria) | No |
| Posición de la cabeza y de los mandos, y controles | Hacer funcionar el juego y colocar los paneles | No (solo memoria) | No |
| Ajustes, mejores puntuaciones, aspectos desbloqueados, progreso, posición del tablero | Tus preferencias y tu progreso | En el almacenamiento privado de la aplicación en el visor, excluido de la copia en la nube y de la transferencia de dispositivo, se borra al desinstalar | No |

La aplicación no accede a las imágenes de las cámaras (el passthrough lo dibuja el sistema Quest) y no graba audio ni vídeo.

## 5. Cuánto tiempo se conservan los datos
- ID de usuario, nombres de usuario y datos de amigos recibidos de Meta: solo en memoria mientras la pantalla de Puntuaciones está abierta; se descartan al salir de ella o al cerrar la aplicación.
- Entradas de las tablas de clasificación y logros: Meta los conserva en tu cuenta de Meta hasta que se eliminan (sección 7).
- Datos locales en el visor (incluida la cola sin conexión): hasta que se envían, hasta que desinstalas la aplicación o hasta que borras sus datos.

## 6. Comunicación de datos y encargados del tratamiento
No vendemos ni compartimos datos de usuario y no usamos analítica, publicidad ni otros encargados del tratamiento. El único destinatario es Meta Platforms, que proporciona la plataforma y gestiona las tablas de clasificación y los logros, conforme a sus propias condiciones y política de privacidad.

## 7. Cómo solicitar la eliminación de tus datos
**Solicitud por correo electrónico:** envía un correo a **mateusz.czardybon@gmail.com** con el asunto **"Super Blocks AR - delete my data"** y tu nombre de usuario de Meta, para que podamos encontrar tus entradas. No envíes contraseñas. Nosotros:
1. confirmaremos la recepción en un plazo de 7 días;
2. eliminaremos todas tus entradas de todas las tablas de clasificación de Super Blocks AR y todos tus logros y su progreso en Super Blocks AR, usando las API de servidor de Meta para desarrolladores de esta aplicación (eliminación de entradas de clasificación y de logros para tu ID de usuario);
3. confirmaremos que se ha completado en un plazo de 30 días desde tu solicitud.
No guardamos ninguna otra copia de tus datos. Conservamos el correo de la solicitud solo el tiempo necesario para tramitarla y responder.

**Datos locales en el visor:** desinstala la aplicación o borra su almacenamiento en los ajustes de aplicaciones del visor. Así se eliminan los ajustes, las puntuaciones locales, los aspectos, la posición del tablero y la cola sin conexión.

**Tu cuenta de Meta:** también puedes gestionar o eliminar tu cuenta de Meta y los datos que Meta guarda sobre ti en el Centro de cuentas de Meta (accountscenter.meta.com).

Según dónde vivas (por ejemplo en la UE/EEE conforme al RGPD), también tienes derecho de acceso, rectificación, supresión, limitación, oposición y portabilidad, y derecho a presentar una reclamación ante la autoridad de protección de datos (en España, la AEPD; en Polonia, el Presidente de la Oficina de Protección de Datos Personales, UODO). Para ejercerlos, escribe al correo indicado arriba.

## 8. Menores
La aplicación es apta para todas las edades (PEGI 3, ESRB Everyone). Los datos de usuario descritos en la sección 3 se tratan a través de la cuenta de Meta del jugador y están sujetos a las normas de edad y a los ajustes de cuenta de Meta. Si eres madre, padre o tutor y quieres que se eliminen los datos de un menor, sigue el procedimiento de la sección 7.

## 9. Seguridad
Los datos de usuario de Meta se intercambian por la propia conexión de Meta a través del Platform SDK y se mantienen solo en la memoria del visor. Los datos locales del juego permanecen en el almacenamiento privado de la aplicación en el visor.

## 10. Cambios en esta política
Si cambia la forma en que la aplicación trata los datos (por ejemplo, una nueva función en línea), actualizaremos esta página y la fecha de entrada en vigor antes de publicar el cambio.

## 11. Contacto
**Dantek Solutions Mateusz Czardybon**, correo electrónico: **mateusz.czardybon@gmail.com**
