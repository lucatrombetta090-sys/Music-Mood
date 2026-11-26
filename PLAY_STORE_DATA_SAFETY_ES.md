# Music-Mood — Borrador de Seguridad de los datos de Google Play

Última actualización: 26 de noviembre de 2026
Política de privacidad oficial: [Política de privacidad de Music-Mood](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY_ES)

Este documento es un borrador operativo para completar la sección **Seguridad de los datos** (Data Safety) de Google Play Console.
No constituye asesoramiento legal. Las declaraciones finales deben verificarse con la build realmente publicada, las bibliotecas incluidas, los SDK activos y las funciones habilitadas.

> **Novedades de esta revisión:** 10 moods (incluido Navidad), idioma español, nueva regla de carátulas (primero la del archivo, búsqueda online solo si falta), Android Auto, Mood Radio y Smart Mix, playlists manuales e inteligentes, resumen "Tu mood" (semana/mes/año), **Radio por Internet** (nuevo servicio externo, ver §7-ter), enlaces a la Política de privacidad corregidos.

## 1. Descripción de la app

Music-Mood es una app Android que analiza la biblioteca musical local del usuario, clasifica las canciones por mood y genera estadísticas personales, BubbleMap, perfil musical y resúmenes de escucha.
La app funciona principalmente en local, en el dispositivo.

Funciones principales:
- acceso a la biblioteca de audio local
- recarga manual de la biblioteca desde Ajustes
- reproductor, minirreproductor y controles en pantalla de bloqueo/notificación
- Android Auto
- análisis de mood en 10 moods: Enérgico, Positivo, Agresivo, Melancólico, Romántico, Relajado, Nostálgico, Concentración, Festivo, Navidad
- clasificación YAMNet / TensorFlow Lite en el dispositivo
- análisis DSP local
- métricas de valencia, activación (arousal), BPM y tonalidad
- BubbleMap valencia/activación
- estadísticas globales
- perfil musical personal (arquetipo y huella emocional)
- resumen "Tu mood" por semana, mes y año
- calibración y restablecimiento de la calibración
- Mood Radio y Smart Mix
- playlists automáticas, manuales e inteligentes
- Radio por Internet (emisoras elegidas por mood)
- integración opcional con Last.fm
- obtención de carátulas desde iTunes/Deezer, solo para canciones sin carátula en el archivo
- exportación CSV
- compartir manualmente imágenes del perfil/informe
- tema navideño de temporada (desactivable)
- idiomas italiano, inglés y español

## 2. URL de la Política de privacidad

Para introducir en Google Play Console (la misma dirección en todo el documento):
[Política de privacidad de Music-Mood](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY_ES)

## 3. Recopilación de datos: configuración general

Respuesta prudente recomendada:

**¿La app recopila o comparte algún tipo de datos de usuario? Sí**, para tres categorías de funciones distintas:
- integración con Last.fm, si está incluida en la build publicada: la app puede enviar nombre de usuario, API key y los parámetros necesarios a la API de Last.fm cuando el usuario pulsa manualmente **Actualizar Last.fm**
- obtención de carátulas: para las canciones **sin carátula incrustada en el archivo**, la app envía título y artista a Apple iTunes Search API y, como alternativa, a Deezer Search API
- Radio por Internet: cuando el usuario inicia una emisora, el dispositivo se conecta al servicio de directorio de emisoras y al servidor de streaming de la emisora (ver §7-ter)

**No**, para los datos que permanecen exclusivamente en el dispositivo y no se envían a servidores del desarrollador ni a terceros.

Nota importante: Google Play exige que el formulario de Seguridad de los datos refleje con precisión la recopilación, el uso compartido y el tratamiento de datos de la app, incluidos los SDK o servicios de terceros que utilice.

## 4. Datos locales tratados pero no enviados a un backend propio

La app puede usar localmente los siguientes datos:
- título, artista, álbum y duración de la canción
- género y año, si están disponibles
- carpeta o ruta local
- carátula incrustada o local
- identificador local de la canción
- mood estimado y confianza
- BPM, valencia, activación, tonalidad, modo mayor/menor
- mood manual elegido por el usuario
- eventos de escucha locales
- resúmenes semanales, mensuales y anuales
- perfil musical personal y huella emocional
- playlists manuales y reglas de las playlists inteligentes
- emisoras elegidas o recientes, si la app las guarda
- datos de calibración
- preferencias del usuario (incluidas las del tema navideño)
- idioma elegido

Estos datos se guardan localmente en el dispositivo y se usan para las funciones de la app.

## 5. Recarga de la biblioteca

La app incluye un botón **Recargar biblioteca** en Ajustes.
Esta función vuelve a leer la biblioteca de audio local mediante MediaStore para detectar canciones añadidas después de la instalación.

No está pensada para borrar análisis de mood, moods manuales, caché de Last.fm, playlists, resúmenes ni datos de calibración.

Seguridad de los datos: no introduce ninguna categoría nueva respecto al acceso a la biblioteca de audio local.

## 6. Análisis de mood, YAMNet, DSP, valencia y activación

La app analiza localmente las canciones para estimar mood, confianza, valencia, activación, BPM, tonalidad y modo mayor/menor.

La app utiliza:
- motor DSP local
- clasificador YAMNet/TensorFlow Lite en el dispositivo
- calibración personalizada
- mood manual elegido por el usuario

Los archivos de audio no se suben a ningún servidor.

Seguridad de los datos: no declarar subida de audio.

## 6-bis. Android Auto, Mood Radio, Smart Mix, playlists y resúmenes

- **Android Auto:** la app ofrece biblioteca, moods, Radio, Smart Mix y playlists al coche conectado mediante las API multimedia de Android. No se envía nada al desarrollador ni a terceros.
- **Mood Radio y Smart Mix:** colas de reproducción generadas en el dispositivo a partir de las canciones locales.
- **Playlists manuales e inteligentes:** guardadas localmente.
- **Resumen "Tu mood":** calculado a partir de los eventos de escucha locales.

Seguridad de los datos: ninguna recopilación ni uso compartido adicional.

## 7. Integración opcional con Last.fm

La integración con Last.fm es opcional.

Si el usuario configura Last.fm, la app puede guardar localmente:
- nombre de usuario de Last.fm
- API key de Last.fm (cifrada mediante Android EncryptedSharedPreferences)
- resumen local de Last.fm y su caché

Cuando el usuario pulsa **Actualizar Last.fm**, la app puede llamar a la API de Last.fm.

Datos de Last.fm obtenidos o tratados por la app: título, artista, álbum, marca de tiempo de escucha, URL de Last.fm de la canción, imagen, estado "now playing" y etiquetas musicales, si están disponibles.

Datos que pueden enviarse a Last.fm:
- nombre de usuario de Last.fm
- API key de Last.fm
- parámetros necesarios para la solicitud a la API

Seguridad de los datos: declarar de forma prudente el uso compartido con Last.fm mientras la integración esté incluida en la build publicada.

## 7-bis. Obtención de carátulas desde Apple iTunes y Deezer

Regla actual: **la carátula incrustada en el archivo siempre tiene prioridad.** La búsqueda online solo se inicia para canciones que no tienen carátula en el archivo.

Servicios contactados:
- **Apple iTunes Search API** ([https://itunes.apple.com/search](https://itunes.apple.com/search)), fuente principal
- **Deezer Search API** ([https://api.deezer.com/search/track](https://api.deezer.com/search/track)), fuente alternativa

Datos enviados:
- título de la canción
- nombre del artista

Datos **no** enviados: API keys personales, identificadores del dispositivo o publicitarios, mood, valencia, activación, BPM, tonalidad, datos de escucha, credenciales de Last.fm, idioma y preferencias del usuario.

Datos recibidos: URL de la imagen de la carátula (otros metadatos devueltos se ignoran).

Almacenamiento local:
- la URL de la carátula se guarda en una caché local para evitar solicitudes repetidas
- la caché también registra las canciones que ya tienen carátula en el archivo, para no buscarlas online
- la caché se puede borrar eliminando los datos de la app

Transporte: HTTPS.

Inicio de la llamada: automático, cuando se necesita la carátula de una canción sin carátula incrustada; no ocurre sin conexión.

Seguridad de los datos: declarar de forma prudente el uso compartido con Apple iTunes y Deezer.

## 7-ter. Radio por Internet

La app permite escuchar emisoras de radio online elegidas por mood.

Cuando el usuario abre la sección o inicia una emisora:
- la app descarga la lista de emisoras del servicio de directorio que utiliza **[por verificar: nombre del servicio y endpoint]**
- el reproductor se conecta directamente al servidor de streaming de la emisora elegida

Datos enviados:
- parámetros de búsqueda (por ejemplo, mood o género de la emisora)
- la dirección IP del dispositivo y los datos técnicos estándar de una solicitud HTTP, visibles para el servicio de directorio y el servidor de la emisora como en cualquier conexión a internet

Datos **no** enviados: canciones o archivos de audio del usuario, moods de la biblioteca, datos de escucha locales, credenciales de Last.fm, identificadores publicitarios.

Inicio de la llamada: solo por acción del usuario.

Seguridad de los datos: la simple conexión a un servidor de streaming, sin enviar datos del usuario, por lo general no se considera recopilación. No obstante, si el servicio de directorio recibe parámetros ligados a las elecciones del usuario, declarar de forma prudente **Actividad en la app → Otras acciones** como compartida, con finalidad Funcionalidad de la app. Verificar también que el servicio no requiera un identificador de la app o del dispositivo.

## 8. Tipos de datos — borrador para Play Console

### Información personal
Posible declaración prudente:
- **ID de usuario**
  - Motivo: nombre de usuario de Last.fm, si el usuario lo configura
  - Finalidad: Funcionalidad de la app; Personalización
  - Opcional: Sí
  - Compartido: Sí, con Last.fm cuando el usuario usa Actualizar Last.fm
  - Cifrado en tránsito: Sí (HTTPS)
- La app no vende estos datos ni utiliza un backend propio.

### Actividad en la app
Posible declaración prudente:
- **Otras acciones**, si Play Console exige declarar eventos de escucha, resúmenes o elecciones de la Radio por Internet.
  - Finalidad: Funcionalidad de la app; Personalización
  - Opcional: Last.fm y Radio por Internet, sí
  - Compartido: eventos locales no; Last.fm sí, de forma prudente; Radio por Internet solo si se cumplen las condiciones del §7-ter

### Audio
- No declarar como recopilado/subido: los archivos de audio permanecen en el dispositivo.
- La app solo envía metadatos de texto (título y artista) a iTunes y Deezer, no contenido de audio.
- La Radio por Internet recibe audio en streaming, pero no envía audio del usuario.

### Archivos e información de música
Posible declaración prudente:
- **Sí**, si Play Console distingue los metadatos musicales como categoría propia
  - Motivo: título y artista enviados a iTunes y Deezer para carátulas que faltan
  - Finalidad: Funcionalidad de la app
  - Opcional: No (activo por defecto, solo para canciones sin carátula incrustada)
  - Compartido: Sí, con Apple iTunes Search API y Deezer Search API
  - Cifrado en tránsito: Sí (HTTPS)

### Fotos y vídeos
- No declarar: la app no accede a la galería de fotos/vídeos. Las carátulas son metadatos musicales.

### Dispositivo u otros IDs
- No declarar, si la build no incluye SDK de analítica, publicidad o informes de fallos.
- Por verificar: Firebase Analytics, Crashlytics, AdMob, otros SDK que lean Android ID o el ID de publicidad, y el servicio de Radio por Internet.

### Ubicación, Contactos, Información financiera, Salud y actividad física, Mensajes
- No: la app no accede a estos datos.

### Archivos y documentos
- La app accede a los archivos de audio mediante permisos multimedia/audio: usar la entrada específica de audio/multimedia.
- No declarar documentos genéricos.

## 9. Prácticas de seguridad

### ¿Se cifran en tránsito todos los datos de usuario que recopila la app?
- Sí: las llamadas a Last.fm, iTunes, Deezer y al servicio de directorio de radio usan HTTPS.
- **Por verificar:** algunas emisoras todavía emiten por HTTP. El stream de audio no contiene datos del usuario, pero si la app permite streams HTTP (cleartext), esta respuesta debe valorarse con cuidado.

### ¿Ofreces a los usuarios una forma de solicitar que se eliminen sus datos?
- Sí. Funciones disponibles:
  - eliminar la configuración y la caché de Last.fm
  - restablecer la calibración
  - eliminar playlists manuales e inteligentes
  - borrar los datos de la app desde los ajustes de Android (incluye caché de carátulas, resúmenes y eventos de escucha)
  - desinstalar la app

### ¿Se cifran en reposo las credenciales del usuario?
- Sí. La API key de Last.fm se guarda en EncryptedSharedPreferences mediante Android Keystore (AES256-GCM).

## 10. Uso compartido de datos

Music-Mood no vende datos de usuario.

La app transfiere datos a servicios externos en los siguientes casos:
- **Last.fm** — solo cuando el usuario configura Last.fm y pulsa **Actualizar Last.fm**.
  - Enviados: nombre de usuario, API key, parámetros de la solicitud
  - Recibidos: escuchas recientes, metadatos, imágenes, etiquetas musicales
- **Apple iTunes Search API** — automáticamente, solo para canciones sin carátula incrustada.
  - Enviados: título, artista
  - Recibidos: URL de la carátula
- **Deezer Search API** — como alternativa cuando iTunes no devuelve resultados.
  - Enviados: título, artista
  - Recibidos: URL de la carátula
- **Radio por Internet** — solo por acción del usuario.
  - Enviados: parámetros de búsqueda de emisoras
  - Recibidos: lista de emisoras y stream de audio

## 11. Conservación y eliminación

Datos guardados localmente:
- análisis de mood y moods manuales
- eventos de escucha y resúmenes
- playlists manuales e inteligentes
- preferencias e idioma elegido
- configuración y caché de Last.fm
- caché de carátulas
- datos de calibración
- datos agregados del perfil musical

Duración: hasta que se borren los datos de la app, se desinstale o se eliminen manualmente.

## 12. Lista de comprobación antes de publicar

- [ ] Política de privacidad online accesible en IT, EN y ES
- [ ] Política de privacidad enlazada dentro de la app
- [ ] Seguridad de los datos coherente con la build publicada
- [ ] Sin SDK de publicidad, analítica ni que lean identificadores del dispositivo
- [ ] Last.fm opcional y manual, API key cifrada
- [ ] iTunes/Deezer declarados como destinatarios, solo para carátulas que faltan
- [ ] Radio por Internet: nombre del servicio de directorio, endpoint y HTTPS verificados
- [ ] Archivos de audio no subidos a ningún servidor
- [ ] Análisis de mood y YAMNet/TFLite ejecutados en el dispositivo
- [ ] Permisos de Android coherentes con las funciones de audio
- [ ] Correo de contacto de privacidad incluido en la política
- [ ] Políticas de privacidad en italiano, inglés y español coherentes
- [ ] README/CHANGELOG actualizados

## 13. Respuestas breves recomendadas

| Pregunta | Respuesta |
|---|---|
| Política de privacidad | [Política de privacidad de Music-Mood](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY_ES) |
| Anuncios | No |
| Datos recopilados | Sí, de forma prudente: usuario/API key de Last.fm (opcional); título y artista para carátulas que faltan; posibles parámetros de la Radio por Internet |
| Datos compartidos | Sí, de forma prudente: Last.fm, Apple iTunes, Deezer, servicio de directorio de la Radio por Internet |
| Cifrado en tránsito | Sí, HTTPS en todas las llamadas de datos |
| Eliminación por el usuario | Sí, mediante funciones de la app y borrado de datos de la app |
| Finalidad | Funcionalidad de la app; Personalización |
| Datos opcionales | Last.fm y Radio por Internet |
| Datos obligatorios | Acceso a la biblioteca de audio local |
