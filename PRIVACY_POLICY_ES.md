# Política de privacidad — Music-Mood

Fecha de entrada en vigor: 26/11/2026

Music-Mood es una app Android diseñada para analizar la biblioteca musical local del usuario, clasificar las canciones por mood, generar estadísticas personales, crear un perfil musical y elaborar resúmenes de escucha por semana, mes y año.

Esta política describe qué datos puede tratar la app, con qué finalidades, dónde se guardan y qué controles tiene el usuario.

## 1. Desarrollador
Music-Mood es un proyecto personal desarrollado por Luca Trombetta.

Contacto de privacidad: lucatrombetta090@mail.com

## 2. Datos tratados por la app
Music-Mood puede tratar datos de la biblioteca musical local del dispositivo, entre ellos:
- título de la canción
- artista
- álbum
- duración
- género, si está disponible
- año, si está disponible
- ruta o carpeta del archivo de audio
- portada local, si está disponible
- identificador local de la canción

Estos datos se usan para mostrar y buscar en la biblioteca, organizar las canciones, reproducir música, analizar el audio, generar estadísticas y crear los resúmenes de escucha.

## 3. Biblioteca local, búsqueda y nuevo análisis
El usuario puede actualizar manualmente la biblioteca desde Ajustes.

Cuando se actualiza el motor de análisis, la app puede proponer volver a analizar la biblioteca. El nuevo análisis solo empieza con el consentimiento del usuario y se hace por completo en el dispositivo. Ni la actualización ni el nuevo análisis borran los moods elegidos manualmente ni las etiquetas ya leídas.

Music-Mood excluye automáticamente pódcast, audiolibros, grabaciones, tonos, notas de voz y audios de las apps de mensajería.

El usuario puede excluir carpetas o canciones y recuperarlas más tarde. Las canciones excluidas no se muestran, reproducen ni analizan, y sus análisis se borran del dispositivo. Las listas de carpetas y canciones excluidas (para las canciones: identificador local, título y artista) se guardan solo en las preferencias locales de la app.

La **búsqueda** en la biblioteca solo usa los datos que ya están en el dispositivo: el texto buscado no se guarda ni se envía.

## 4. Análisis del mood
La app puede guardar localmente:
- mood estimado y confianza de la clasificación
- valencia, arousal, BPM estimado, tonalidad y modo
- el mood cambiado manualmente por el usuario, si lo hay
- puntuaciones de todos los moods, mood secundario y motor de análisis usado
- mood deducido de las etiquetas de MusicBrainz y estado de la lectura, si la opción está activa
- si la canción es navideña, según título, álbum, género, etiquetas o elección del usuario

Estos datos se usan solo para las funciones internas de la app: biblioteca, reproductor, "¿Por qué este mood?", BubbleMap, estadísticas, perfil, playlists y resúmenes de escucha.

## 5. Valencia, arousal y BubbleMap
La valencia representa cuánto tiende una canción a percibirse como positiva o negativa; el arousal, su nivel de intensidad. Esta información se usa para la BubbleMap, las estadísticas, la huella del perfil y las playlists automáticas.

## 6. Clasificación YAMNet y DSP local
Music-Mood usa un motor de análisis local basado en DSP y, si está activado, un clasificador YAMNet/TensorFlow Lite. El análisis de audio se hace por completo en el dispositivo: **los archivos de audio nunca se envían fuera**.

## 7. Mood manual
El usuario puede cambiar manualmente el mood de una canción. El mood elegido por el usuario tiene prioridad sobre el calculado. El usuario puede quitar la corrección en cualquier momento.

## 8. Eventos de escucha y resúmenes "Tu mood"
Music-Mood registra localmente los eventos de escucha (identificador local de la canción, mood y hora) para generar los resúmenes **Tu mood** por semana, mes y año. Los resúmenes pueden incluir:
- número de escuchas y tiempo de escucha estimado
- mood dominante y distribución de moods
- canciones y artistas más escuchados
- evolución por días, semanas o meses
- comparación con el periodo anterior

Los resúmenes se calculan en el dispositivo. Cada lunes la app puede mostrar una notificación con el resumen de la semana que acaba de terminar.

Los resúmenes semanales guardados por versiones anteriores (Weekly Report) siguen en la base de datos local, pero ya no se muestran.

Mood Radio y Smart Mix guardan localmente la lista de canciones escuchadas en las últimas 48 horas, para no repetirlas enseguida. El historial "Escuchadas recientemente" guarda localmente hasta 200 escuchas, incluidas las de Android Auto. Estas listas contienen solo el identificador local de la canción y la hora, no salen del dispositivo y el historial se puede vaciar en cualquier momento.

## 9. Perfil musical personal
El perfil (arquetipo, huella emocional, moods principales) se genera localmente. Las canciones navideñas no se usan para el arquetipo, la huella ni los moods principales.

## 10. Calibración del clasificador
La calibración usa valores medios de la biblioteca (valencia, arousal, BPM, número de canciones analizadas) y se hace en el dispositivo. El usuario puede aplicarla o reiniciarla desde Ajustes. Los ajustes de calibración quedan excluidos de la copia de seguridad de Android.

## 11. Playlists
Las playlists automáticas se crean localmente. Las playlists creadas por el usuario (nombre y lista de identificadores locales de las canciones) se guardan solo en el dispositivo. Las playlists no se envían a ningún backend.

## 12. Reproductor, widget y Android Auto
Las preferencias de audio (ecualizador, crossfade, fundido entre canciones, normalización del volumen) se guardan solo en el dispositivo. Para la normalización la app lee el ReplayGain de los metadatos del archivo o estima el volumen de la canción analizando 20 segundos en el dispositivo; el valor estimado se guarda localmente para no repetir el cálculo. El temporizador no se guarda.

El **widget** muestra en la pantalla de inicio el título, el artista, la portada y el mood de la canción que suena. Estos datos se quedan en el dispositivo.

En **Android Auto** la app muestra biblioteca, moods, playlists e información de las canciones. Los datos pasan del teléfono al coche y no se envían a servidores de Music-Mood. El uso de Android Auto se rige por las condiciones y la política de privacidad de Google.

## 13. Etiquetas de MusicBrainz (opcionales)
Si la opción está activa, Music-Mood puede consultar en segundo plano el servicio público **MusicBrainz** para cada canción de la biblioteca, enviando el título de la canción y el nombre del artista, para recibir las etiquetas de la comunidad asociadas.

La app guarda localmente solo:
- el mood deducido de las etiquetas
- si entre las etiquetas hay etiquetas navideñas
- el estado de la lectura, usado para reanudar desde las canciones que faltan

Las etiquetas no se guardan. No hace falta cuenta. El usuario puede detener y reanudar la lectura desde Ajustes o desde la notificación; al desactivar la opción, la lectura se detiene y se borran los moods deducidos.

Política de MusicBrainz (MetaBrainz Foundation): [https://metabrainz.org/privacy](https://metabrainz.org/privacy)

## 14. Cuenta de ListenBrainz (opcional)
Si el usuario conecta su cuenta de **ListenBrainz**, la app guarda localmente el nombre de usuario y el token del usuario. El token se cifra con las API de seguridad de Android y queda excluido de la copia de seguridad.

Cuando el usuario pulsa **Actualizar escuchas** en Ajustes, Music-Mood pide a ListenBrainz las escuchas del usuario de los últimos 7 días (o, si no hay, las últimas 50). Los datos recibidos pueden incluir título, artista, álbum y hora de escucha. La app los compara con la biblioteca local, asigna un mood a cada escucha y los guarda como eventos de escucha locales, usados en los resúmenes "Tu mood".

Music-Mood no envía sus propias escuchas a ListenBrainz y no pide la contraseña.

Política de ListenBrainz (MetaBrainz Foundation): [https://metabrainz.org/privacy](https://metabrainz.org/privacy)

## 15. Portadas y fotos de artistas
Cuando la portada no está en los metadatos de la canción, Music-Mood puede buscarla mediante:
- **Apple iTunes Search API** ([https://itunes.apple.com/search](https://itunes.apple.com/search)), fuente principal
- **Deezer Search API** ([https://api.deezer.com](https://api.deezer.com)), fuente de respaldo

Para las portadas solo se envían el título de la canción y el nombre del artista. Para las **fotos de los artistas** que aparecen en los resúmenes "Tu mood", la app puede consultar Deezer enviando solo el nombre del artista.

No se transmite ningún otro dato (identificadores del dispositivo o publicitarios, moods, datos de escucha). Las peticiones usan HTTPS y las direcciones de las imágenes se guardan en la caché local. Sin conexión la app muestra una imagen de sustitución.

Políticas: Apple [https://www.apple.com/legal/privacy/](https://www.apple.com/legal/privacy/) · Deezer [https://www.deezer.com/legal/personal-datas](https://www.deezer.com/legal/personal-datas)

## 16. Radio por Internet
Cuando el usuario abre la **Radio por Internet**, Music-Mood pide al directorio público **radio-browser.info** la lista de emisoras asociadas al mood elegido. Cuando el usuario inicia una emisora, la app envía a radio-browser.info el identificador de la emisora, como prevé el servicio para contar las escuchas.

El audio y el logotipo de la emisora se descargan directamente de los servidores de la emisora. Como en cualquier escucha en streaming, la emisora recibe la dirección IP del dispositivo.

Las emisoras no se registran en el historial ni en los eventos de escucha. El tratamiento de datos por parte de radio-browser.info y de las emisoras se rige por sus propias políticas.

## 17. Copia de seguridad, restauración y exportación
A petición del usuario, Music-Mood puede crear un archivo de copia de seguridad con los análisis, los moods elegidos por el usuario y las playlists, guardado donde el usuario elija. La copia no contiene tokens ni credenciales. El usuario puede restaurar una copia o exportar los análisis a un archivo CSV. Estas operaciones solo se hacen tras una acción explícita del usuario.

## 18. Idioma y aspecto
La app guarda localmente el idioma elegido (italiano, inglés o español) y las preferencias del aspecto navideño (tema, nieve). Según estas preferencias la app puede cambiar su icono; el cambio se hace en el dispositivo.

## 19. Finalidades del tratamiento
Los datos se tratan para:
- mostrar, buscar y organizar la biblioteca musical local
- reproducir música, también desde el widget y en Android Auto
- clasificar las canciones por mood y explicar el resultado
- permitir correcciones manuales del mood
- calcular valencia, arousal, BPM y tonalidad y generar la BubbleMap
- calibrar el clasificador
- generar estadísticas, perfil musical y resúmenes "Tu mood"
- crear playlists automáticas y playlists del usuario
- ofrecer escucha continua (Mood Radio y Smart Mix) y la Radio por Internet
- usar de forma opcional las etiquetas de MusicBrainz y las escuchas de ListenBrainz
- obtener portadas y fotos de artistas
- aplicar ecualizador, crossfade, fundido, normalización del volumen y temporizador
- permitir copia de seguridad, restauración, exportación y compartición manual

## 20. Conservación de los datos
Los datos se guardan en el dispositivo del usuario hasta que el usuario los borra con las funciones de la app, borra los datos de la app o la desinstala. Pueden guardarse localmente:
- análisis de mood, moods manuales e indicación navideña
- eventos de escucha, incluidos los importados de ListenBrainz
- informes semanales de versiones anteriores
- historial (hasta 200 escuchas) y escuchas de las últimas 48 horas
- playlists del usuario
- listas de carpetas y canciones excluidas
- datos de calibración y del perfil
- usuario y token de ListenBrainz (cifrado)
- moods deducidos de las etiquetas de MusicBrainz y estado de la lectura
- caché de portadas, fotos de artistas y emisoras de radio
- ganancias estimadas para la normalización del volumen
- preferencias (idioma, aspecto, audio)

## 21. Comunicación de datos
Music-Mood no vende datos personales y no usa un backend propio. Las peticiones a servicios externos son solo las descritas en las secciones 13–16. El tratamiento por parte de estos servicios se rige por sus políticas.

## 22. Seguridad
Music-Mood aplica un enfoque de minimización de datos. Las funciones principales se ejecutan en el dispositivo. Las peticiones a servicios externos usan HTTPS; los flujos de audio de las emisoras usan la conexión que ofrece la emisora. El token de ListenBrainz está cifrado y excluido de la copia de seguridad de Android.

## 23. Permisos de Android
Music-Mood puede pedir permisos para acceder a los archivos de audio y para mostrar notificaciones. Los permisos se usan para leer, mostrar, reproducir y analizar las canciones y para mostrar el progreso del análisis y el resumen semanal. El usuario puede revocarlos desde los ajustes de Android.

## 24. Compartir manualmente
El usuario puede compartir manualmente una imagen del perfil o de un resumen "Tu mood". La compartición solo se hace tras una acción explícita del usuario.

## 25. Menores
Music-Mood no está diseñada específicamente para niños y no recoge conscientemente datos personales de menores.

## 26. Control del usuario
El usuario puede:
- revocar los permisos de Android, borrar los datos de la app o desinstalarla
- excluir y recuperar carpetas y canciones
- desactivar las etiquetas de MusicBrainz o detener su lectura
- no conectar ListenBrainz, o quitar la cuenta y los datos guardados
- vaciar el historial
- volver a analizar la biblioteca y reiniciar la calibración
- desactivar ecualizador, crossfade, fundido y normalización
- no usar la Radio por Internet
- desactivar el tema, el icono y la nieve navideños
- trabajar sin conexión para no obtener portadas ni fotos de artistas

## 27. Política de privacidad en línea
La política de privacidad está disponible en línea: [Política de privacidad en línea](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY). También se puede ver una copia en la pantalla Información de la app.

## 28. Cambios en esta política
En caso de cambios importantes, se actualizará la fecha de entrada en vigor.

**Versión 1.0.1:** se elimina el análisis de las letras; la app ya no contacta con LRCLIB.

**Versión 1.2.0:** mood Navidad, Mood Radio y Smart Mix con memoria local de las últimas 48 horas, Android Auto, tema e icono navideños, exclusión de pódcast y audiolibros y elección de carpetas.

**Versión 1.5.0:** exclusión de canciones, historial, temporizador, ecualizador y fundido.

**Versión 1.6.0:** Last.fm sustituido por MusicBrainz (etiquetas, sin cuenta) y ListenBrainz (importación opcional de escuchas); playlists del usuario; copia de seguridad y restauración; fotos de artistas desde Deezer.

**Versión 1.7.0:** resúmenes "Tu mood" por semana, mes y año en lugar del Weekly Report; búsqueda local en la biblioteca; Radio por Internet mediante radio-browser.info; crossfade y normalización del volumen; widget de la pantalla de inicio; actualización de las escuchas de ListenBrainz desde Ajustes.

## 29. Contacto
Para preguntas sobre esta política de privacidad o sobre el tratamiento de datos: lucatrombetta090@mail.com
