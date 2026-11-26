# 🎵 Music-Mood

**Music-Mood** es una app Android que analiza la biblioteca musical local y convierte cada canción en un pequeño mapa emocional: mood, BPM, tonalidad, valencia, arousal, perfil musical personal, BubbleMap y el resumen **Tu mood** por semana, mes y año.

El objetivo es sencillo: **escuchar tu música de forma más inteligente, personal y visual**.

## ✨ Por qué instalarla
Music-Mood no es solo un reproductor. Es una app para descubrir **cómo suena emocionalmente tu biblioteca**.

Con Music-Mood puedes:
- 🎧 explorar tus canciones locales y **buscarlas** por canción, artista, álbum, género y año
- 🧠 clasificar las canciones en 10 moods musicales, incluido 🎄 Navidad, con un mood secundario cuando la canción tiene dos
- ℹ️ entender **por qué** una canción tiene ese mood
- 🤖 usar YAMNet como clasificador avanzado
- 📍 ver las canciones en la BubbleMap valencia/arousal
- 📊 generar estadísticas y exportarlas a CSV
- 🧬 crear tu perfil musical personal
- 🎉 revisar tus escuchas con **Tu mood**: semana, mes y año
- 🖼️ compartir imágenes del perfil y de los resúmenes
- 🌍 usar la app en italiano, inglés o español
- 📻 escuchar música sin fin con **Mood Radio** y **Smart Mix**
- 📡 escuchar la **Radio por Internet** elegida por mood
- 🎚️ usar ecualizador, **crossfade**, fundido, **normalización del volumen** y temporizador
- 🧩 controlar la música desde el **widget** de la pantalla de inicio
- 🚗 usar la app en **Android Auto**
- 🎶 crear tus playlists
- 💾 hacer copias de seguridad y restaurar análisis y playlists

## 🧠 El corazón de la app: mood, valencia y arousal
Music-Mood interpreta cada canción con un modelo emocional bidimensional basado en **valencia** y **arousal**.

### 💜 Valencia
La **valencia** indica cuánto tiende una canción a percibirse como positiva, agradable y luminosa, o negativa, oscura y melancólica.

```
negativo  ─────────────── positivo
```

### ⚡ Arousal
El **arousal** es el nivel de activación: cuánto una canción es tranquila y suave o enérgica e intensa.

```
tranquilo  ─────────────── intenso
```

### 🫧 BubbleMap
La **BubbleMap** usa estos dos ejes para situar las canciones en un espacio emocional continuo:

```
                    Arousal alto
                         ↑
     intenso/oscuro      │   positivo/intenso
                         │
Valencia negativa ───────┼───────  Valencia positiva
                         │
     triste/tranquilo    │   positivo/tranquilo
                         ↓
                    Arousal bajo
```

Ejemplos intuitivos:
- 😔 una canción melancólica suele tener **valencia negativa** y **arousal bajo**
- 🔥 una canción agresiva suele tener **valencia negativa** y **arousal alto**
- ☀️ una canción positiva suele tener **valencia positiva**
- 🌿 una canción relajada suele tener **arousal bajo**

Este enfoque se inspira en el modelo circumplejo de las emociones. Más información: [Circumplex Model of Affect: Valence and Arousal Explained](https://psychologyfanatic.com/circumplex-model-of-arousal-and-valence/).

## 🤖 Clasificación avanzada con YAMNet
Music-Mood usa un enfoque híbrido:
- **YAMNet** para la clasificación de audio avanzada
- **DSP local** para BPM, tonalidad, valencia, arousal y respaldo
- **reglas musicales** para los casos difíciles: las canciones dance no acaban en moods tranquilos y las baladas lentas no se leen como enérgicas
- **etiquetas de MusicBrainz** como segunda opinión opcional
- **calibración personalizada** para adaptar el modelo a tu biblioteca
- **mood manual** para corregir el resultado cuando quieras decidir tú

YAMNet es una red neuronal preentrenada que reconoce 521 clases de audio del corpus AudioSet. Ver: [Sound classification with YAMNet - TensorFlow Hub](https://www.tensorflow.org/hub/tutorials/yamnet) y [YAMNet README - TensorFlow Models](https://github.com/tensorflow/models/tree/master/research/audioset/yamnet).

En Music-Mood, YAMNet es una parte del motor de clasificación, no la única fuente de verdad.

## 🎭 Los 10 moods

| Mood | Significado |
|---|---|
| ⚡ Enérgico | alta activación, fuerza, movimiento |
| ☀️ Positivo | luminoso, agradable, buen rollo |
| 🔥 Agresivo | intenso, fuerte, contundente |
| 🌧️ Melancólico | oscuro, delicado, introspectivo |
| 🕯️ Romántico | cálido, íntimo, emotivo |
| 🌿 Relajado | tranquilo, suave, sereno |
| 📼 Nostálgico | recuerdos, matices |
| 🎯 Concentración | foco, equilibrio, orden |
| 🎉 Festivo | fiesta, entusiasmo, ligereza |
| 🎄 Navidad | canciones navideñas, reconocidas por título, álbum, género y etiquetas de MusicBrainz; se quedan en Navidad todo el año |

## 📱 Funciones principales

### 🎧 Biblioteca musical local
- secciones de canciones, artistas, álbumes, géneros, años y carpetas
- **búsqueda** (lupa sobre "Analizar todo") por canciones, artistas, álbumes, géneros y años, sin distinguir mayúsculas ni tildes
- orden por título, BPM, valencia y arousal, con índice lateral rápido
- pódcast, audiolibros, grabaciones, tonos y notas de voz excluidos automáticamente
- elección de las carpetas incluidas y exclusión de canciones, gestionable también desde Ajustes → Datos
- mensaje claro cuando el teléfono no tiene canciones
- historial de las últimas escuchas por día

### ▶️ Reproductor, minirreproductor y widget
- reproductor a pantalla completa y minirreproductor siempre visible
- toca la notificación para volver a la canción que suena
- pausa automática cuando empieza otro audio y al desconectar los auriculares
- **temporizador**: 15, 30, 45, 60 minutos o final de la canción
- **ecualizador**: desactivado, automático por mood o preajustes del teléfono
- **crossfade** de 3, 6 o 9 segundos: las canciones se superponen sin pausas
- **fundido entre canciones**: 2, 4 o 6 segundos
- **normalización del volumen** con ReplayGain o estimación en el teléfono
- **widget** para la pantalla de inicio con portada, mood, controles, Radio y Smart Mix
- sin pausas entre pistas en los formatos compatibles

### 📡 Radio por Internet
- emisoras elegidas por mood del directorio público radio-browser.info
- Siguiente/Anterior para pasar de una emisora a otra, también desde la notificación, el widget, Bluetooth y Android Auto

### 🧠 Análisis del mood
- clasificación automática, con mood secundario cuando la canción tiene dos cercanos
- valencia, arousal, BPM estimado, tonalidad y modo
- soporte de YAMNet y respaldo DSP
- **"¿Por qué este mood?"**: los 3 primeros moods en porcentaje, los factores de audio que más han pesado, la posición en la BubbleMap y el efecto de las etiquetas de MusicBrainz

### 🏷️ Mood manual
**El mood que eliges siempre tiene prioridad**: estadísticas, perfil, BubbleMap y playlists lo usan enseguida. Al quitar la corrección vuelves al mood calculado.

### 🔄 Nuevo análisis de la biblioteca
Cuando el motor de análisis mejora, la app propone volver a analizar la biblioteca, ahora o más tarde desde Ajustes. Solo se rehace la parte de audio: **los moods que elegiste y las etiquetas ya leídas se conservan**.

### 📊 Stats y 🫧 BubbleMap
- distribución de moods, BPM medio, valencia y arousal medios, tonalidad más frecuente, artistas principales
- exportación CSV
- BubbleMap: toca las burbujas para ver título, artista y mood

### 🧬 Perfil musical personal
- arquetipo musical dominante
- huella emocional en radar
- imagen del perfil para compartir

### 🎉 Tu mood: semana, mes y año
- una sola pantalla con las vistas **Semana · Mes · Año** y flechas para los periodos anteriores
- mood dominante, distribución de moods, escuchas, tiempo de escucha estimado, canciones distintas y BPM medio
- gráfico por días, semanas o meses, con el periodo con más escuchas y el más enérgico
- comparación con el periodo anterior
- canciones y artistas más escuchados, con portada y foto del artista
- imagen para compartir de cada periodo
- notificación del lunes con el resumen de la semana que acaba de terminar
- sustituye al Weekly Report de versiones anteriores

### 🎶 Playlists
- playlists automáticas coherentes con el mood: cada preset usa moods permitidos, moods bloqueados y filtros de arousal, BPM y valencia
- **Para ti ahora**
- playlists creadas por ti

### 🌐 MusicBrainz y ListenBrainz (opcionales)
- **etiquetas de MusicBrainz** como segunda opinión sobre el mood, sin cuenta, con Detener/Reanudar
- **cuenta de ListenBrainz** para importar tus escuchas con **Actualizar escuchas** en Ajustes; cuentan en los moods de "Tu mood"

### 💾 Copia de seguridad y restauración
- copia en un archivo de análisis, moods elegidos por ti y playlists
- restauración y exportación CSV desde Ajustes

### 🌍 Idiomas
🇮🇹 Italiano · 🇬🇧 English · 🇪🇸 Español

En el primer inicio la app muestra la elección del idioma **antes de pedir los permisos**. El idioma predeterminado es el italiano.

## 🎯 Calibración personalizada
La calibración usa la biblioteca ya analizada para adaptar el clasificador a tu perfil medio.
- 0.0 = sin calibración
- 0.5 = calibración equilibrada
- 1.0 = máxima adaptación

El **reinicio de la calibración** devuelve cada canción a su mood original. Los moods que elegiste no cambian.

## 📻 Mood Radio y ♾️ Smart Mix
- **Mood Radio**: cola infinita en un mood, con BPM coherente y de vez en cuando una canción de un mood cercano
- **Smart Mix**: empieza por una canción y se mueve poco a poco entre moods cercanos; si saltas una canción en menos de 30 segundos el mix cambia de dirección
- sin canciones escuchadas en las últimas 48 horas ni el mismo artista varias veces seguidas

## 🚗 Android Auto
- **Moods**: todos los moods, con la Radio como primer elemento de cada uno
- **Playlists**
- **Más**: Smart Mix, Mix aleatorio, Álbumes, Artistas, Géneros y Carpetas

## 🎄 Navidad
- mood Navidad todo el año, excluido del perfil, el arquetipo y el radar
- del 15/11 al 6/1: chip Navidad primero, tema navideño, nieve en la Biblioteca e icono con gorro
- tema e icono configurables en Ajustes → Navidad; la nieve se puede apagar por separado

## 📖 Guía
La guía está disponible en la app (⚙️ Ajustes → Guía, o el icono ❓ en la Biblioteca) y en línea: [Guía de Music-Mood](https://lucatrombetta090-sys.github.io/Music-Mood/GUIDE).

## 🔐 Privacidad y datos locales
El análisis de audio se hace en el dispositivo y no existe un backend propio. Los servicios externos que se contactan son:
- **MusicBrainz**, para las etiquetas de las canciones, si la opción está activa
- **ListenBrainz**, solo si conectas tu cuenta
- **Apple iTunes** y **Deezer**, para las portadas que faltan y las fotos de los artistas
- **radio-browser.info** y las emisoras elegidas, solo cuando usas la Radio por Internet

Política de privacidad: [Política de privacidad de Music-Mood](https://lucatrombetta090-sys.github.io/Music-Mood/PRIVACY_POLICY).

## 🛠️ Stack técnico
Kotlin · Android · Media3 · Room · WorkManager · Material Components · AppCompat (idioma por app) · Chaquopy · Python · NumPy / Mutagen · YAMNet / TensorFlow Lite / MediaPipe Tasks Audio

## 🚀 Compilación
Recomendado: Android Studio reciente, JDK 17, Android SDK configurado.

```
./gradlew assembleDebug
```

## 📦 Estado actual (1.7.0)
Novedades de la 1.7.0:
- búsqueda en la biblioteca por canciones, artistas, álbumes, géneros y años
- **Tu mood** por semana, mes y año, en lugar del Weekly Report
- Radio por Internet por mood, con Siguiente/Anterior entre emisoras
- crossfade sin pausas y normalización del volumen
- widget para la pantalla de inicio
- "Actualizar escuchas" de ListenBrainz en Ajustes
- gestión de las canciones excluidas desde Ajustes
- mensaje correcto con la biblioteca vacía

Desde la 1.6.0:
- etiquetas de MusicBrainz y escuchas de ListenBrainz en lugar de Last.fm
- barra inferior Biblioteca · Playlists · Stats · Perfil
- playlists propias, copia de seguridad y restauración
- fotos de los artistas en los resúmenes

Se mantienen todas las funciones de las versiones anteriores: análisis con YAMNet y DSP, mood manual, BubbleMap, estadísticas, perfil, calibración, playlists automáticas, Mood Radio y Smart Mix, Android Auto, Navidad, historial, temporizador y ecualizador.

## 🗺️ Hoja de ruta
- mejorar aún más playlists y recomendaciones
- reconocer mejor las baladas melancólicas
- actualizar las capturas de la tienda

## 👤 Autor
**Luca Trombetta**

## 📄 Licencia
MIT
