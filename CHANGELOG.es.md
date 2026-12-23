# Cambios

[English](CHANGELOG.md) · **Español**

## 0.11.9 — 2026‑12‑23 (estable)

- **Arreglado: «Rodea para buscar» dentro de las apps en Android 17.** Tras la actualización a Android 17, Vista + R3 y el asa solo abrían la búsqueda en la pantalla de inicio. Dentro de una app, G9 Control creía que la barra de navegación estaba oculta, deslizaba antes para mostrarla y salía la barra de tareas, así que la búsqueda no se abría. Ahora lee bien el estado de la barra, tanto visible como en apps a pantalla completa.
- **Arreglado: barra de estado con el tema claro.** Con el sistema en tema claro, la hora y los iconos de la barra de estado salían negros sobre el fondo oscuro de la app. Ahora son siempre claros, porque la app siempre es oscura.

## 0.11.8 — 2026‑12‑09 (estable)

- **Brillo del Arcoíris y del Multicolor en todos los G9 无极.** Dos probadores superaron en su G9 无极 las «Pruebas pendientes» de la 0.11.7 (gracias, [issue #2](https://github.com/JRobertoMA/g9-control-center/issues/2)), así que el deslizador Brillo regula los dos efectos en cualquier G9 无极, sin hacer las pruebas.
- **Al restaurar también vuelve el brillo del arcoíris.** «Restaurar todo», los perfiles y las pruebas guiadas devuelven el brillo del arcoíris aunque los anillos estén en Fijo, Respiración o Apagado, donde el mando no lo guarda. Los anillos se ven un instante en Arcoíris antes del efecto guardado. Antes podía quedar cambiado: por ejemplo, después de la prueba de valores de fábrica.

## 0.11.7 — 2026‑12‑07 (estable)

- **Brillo del Arcoíris y del Multicolor en el G9 无极, con «Pruebas pendientes».** El probador del [issue #2](https://github.com/JRobertoMA/g9-control-center/issues/2) confirmó que, en el G9 无极, el deslizador Brillo no cambiaba nada con Arcoíris ni con Multicolor. Era lo esperado: el deslizador cambiaba el brillo del color, que esos efectos ignoran. Según su firmware, el G9 无极 guarda su brillo en un ajuste aparte. G9 Control ofrece ahora dos pruebas cortas en la banda azul **Pruebas pendientes** de la pantalla Mando: los anillos pasan a Arcoíris y luego a Multicolor, muy tenues, y tú dices si lo ves. Después se restaura tu configuración. Cuando las dos se superan y envías el diagnóstico, el deslizador regula el brillo de los dos efectos en esa tablet.
- **Velocidad con Multicolor** (G9 无极): el deslizador Velocidad ya está activo también con ese efecto.
- **Arreglado:** con Arcoíris, el pulgar del deslizador de brillo quedaba un poco a la izquierda del de Velocidad al mismo valor. Ahora los dos usan la misma escala de 0 a 100; el mínimo sigue siendo 1 %, porque el 0 % apaga el arcoíris.
- **Pruebas pendientes:** el aviso antes de empezar nombra solo las pruebas que se van a hacer. Antes decía siempre que el mando vibraría, se restablecería a los valores de fábrica y pasaría a DS5, aunque esas pruebas ya estuvieran hechas.

## 0.11.6 — 2026‑12‑06 (estable)

- **Los atajos de la tablet solo responden a los mandos Legion G9.** Vista + botón y el asa en pantalla reaccionaban a cualquier mando del mismo fabricante (GameSir) y a cualquier mando de Xbox 360. Ahora solo reaccionan a los modelos G9 que admite G9 Control, en modo Android, DS5 o Xbox. Así G9 Control puede convivir con otras apps de atajos, como G8 Control para el GameSir G8+.
- **Brillo del arcoíris también en el G9 (2025).** Quien abrió el [issue #2](https://github.com/JRobertoMA/g9-control-center/issues/2) leyó el firmware del G9 (2025), y trata el brillo del arcoíris igual que el G9 2026. Aún no se ha probado en un G9 (2025) real. Si tienes uno, compruébalo: pon los anillos en Arcoíris, pulsa M + stick izquierdo ↑ y toca **Leer configuración**. El deslizador Brillo debería cambiar. El G9 无极 sigue como antes hasta que lo comprueben los probadores.

## 0.11.5 — 2026‑12‑05 (estable)

- **Brillo del arcoíris (G9 2026):** con el efecto Arcoíris, el deslizador **Brillo** del anillo regula ahora el brillo del arcoíris (1–100 %). El mando lo guarda en un byte que Fijo y Respiración ignoran; gracias a quien abrió el [issue #2](https://github.com/JRobertoMA/g9-control-center/issues/2), que lo encontró en el firmware. Con Arcoíris, el tono y la saturación quedan desactivados, porque no los usa. Los perfiles y respaldos guardados con Arcoíris también restauran su brillo. Aún sin comprobar en el G9 (2025) y el G9 无极, así que en ellos funciona como antes.
- **Arreglado: «Sincronizar» de los anillos.** Salía apagado cuando los dos anillos tenían el mismo efecto pero guardaban colores distintos (por ejemplo, dos arcoíris), y solo cambiaba un anillo. Ahora compara solo lo que usa el efecto y sigue encendido después de aplicar.
- **Aviso de GAME_HUB:** la app de Lenovo deja el mando en un submodo (GAME_HUB) en el que un botón trasero asignado a Home solo funciona manteniéndolo: una pulsación corta no hace nada. G9 Control avisa ahora cuando lee ese submodo (pantalla Mando y botones traseros). Al desconectar el mando y volver a conectarlo, vuelve al submodo normal.

## 0.11.4 — 2026‑12‑03 (estable)

Gracias a todos los que enviaron diagnósticos. La mayoría de estos arreglos son para las macros de más de 11 pasos, creadas con la app de Lenovo:

- **Al volver a leer se conservan los eventos de macro ya leídos.** Después de una macro larga, el firmware del mando se cuelga si se vuelven a leer eventos de macro, así que G9 Control deja de leerlos hasta que reconectes el mando. Antes, al volver a leer también se perdían los que ya se habían leído.
- **Un estado más claro al terminar la lectura:** dice cuántos eventos de macro quedaron sin leer y por qué, en lugar de un «27/31» que parecía un fallo del mando.
- **Si el mando deja de responder, la lectura se detiene.** En lugar de una lista de errores, sale un solo aviso: el mando suele reiniciarse solo en unos 20 segundos y se vuelve a leer al reconectar. Puede pasar cuando la app de Lenovo acaba de leer una macro larga.
- **Luz del botón Home:** ya no se manda una corrección para la parte del color que el mando no guarda (el tono de un gris, o cualquier color con brillo 0).
- **Registro:** «Mando detectado en modo Xbox» (o DS5) sale una sola vez, no cada vez que la app lo comprueba.

## 0.11.3 — 2026‑11‑19 (estable)

- **Nueva tarjeta «Acerca de»** al final de la pantalla Mando: la versión de la app, un enlace a la [web del proyecto](https://jrobertoma.github.io/g9-control-center/es/) y un enlace opcional para apoyar G9 Control por PayPal. El apoyo es voluntario y no desbloquea nada.
- **Seguridad:** las órdenes que otras apps envían a G9 Control ya se ignoran (solo funcionan en las versiones de desarrollo), y la consola hex sigue la lista de comandos admitidos de cada mando, también la del G9 2026.
- **Ventanas estrechas y fuente grande** (tablet en vertical, pantalla dividida, fuente del sistema más grande):
  - la pantalla Avanzado pasa a una columna, así que la consola se puede usar;
  - cada evento de macro ocupa dos filas, así que ya no se cortan los nombres de tecla ni los tiempos;
  - el estado de arriba ocupa como mucho dos líneas, y del respaldo solo se muestra el nombre del archivo;
  - la tarjeta del mando pone el dibujo encima de los datos.
- **Corregido:**
  - «Modo actual» decía Android con el mando en DS5;
  - al cambiar el idioma con la app abierta, la tarjeta del mando ocultaba cuatro filas hasta la siguiente lectura;
  - un efecto de luz que la app no conoce ahora muestra un aviso, en vez de no marcar nada.
- Revisamos en el mando dos peticiones del hilo de XDA:
  - **Invertir los ejes de los sticks:** el firmware del G9 no lo admite (los comandos existen en el software de Lenovo, pero el mando los ignora). Usa la opción «invertir Y» de cada juego.
  - **Un botón trasero como atajo de Android:** no es fiable. El Home físico envía la misma tecla y los dobles toques rápidos se pierden. **Vista + B = Atrás** (combinaciones del modo tablet) sigue funcionando.

## 0.11.2 — 2026‑11‑19 (estable)

Gracias al primer usuario de un G9 无极 (Wuji) que hizo las pruebas pendientes:

- **G9 无极: pasar a modo DS5, la vibración inmediata y los valores de fábrica quedan activados para todos.** Los tres G9 (2026, 2025 y 无极) tienen ya soporte completo, así que la banda de pruebas pendientes ya no aparece.
- **Corregido: falso «no verificado» al ajustar una luz con poco brillo o poca saturación.** El mando guarda los colores en RGB, así que un color tenue solo se puede guardar de forma aproximada. La comprobación ya lo tiene en cuenta y sigue detectando los errores reales.

## 0.11.1 — 2026‑11‑18 (estable)

Gracias al primer usuario de un G9 (2025) que hizo las pruebas pendientes:

- **G9 (2025): pasar a modo DS5, la vibración inmediata y los valores de fábrica quedan activados para todos.** Ya no hace falta hacer las pruebas pendientes.
- Ya se conocen las luces de fábrica del G9 (2025) (son las mismas que en el G9 2026), y el restablecer de fábrica las comprueba.
- Corregido: una línea inofensiva, «No enviado: 04 00 …», en el registro tras la prueba de vibración inmediata.

## 0.11.0 — 2026‑11‑17 (estable)

Todo lo de las dos versiones de prueba 0.11.0, y además:

- **Chino simplificado (简体中文).** La app sigue el idioma del sistema, o puedes elegirlo en Ajustes → Apps → G9 Control → Idioma.
- **El diagnóstico incluye la firma de la app y quién la instaló.** Sirven para distinguir la app oficial de copias modificadas. Las APK modificadas no reciben actualizaciones: descarga G9 Control solo de este repositorio.

Novedades desde la 0.10.1, si vienes de la versión estable:

- **Pasar a modo DS5 desde la app** (G9 2026). DS5 es el único modo en que los juegos hacen vibrar el mando, y la app lo devuelve a Android.
- **Probar la vibración en modo Android** (G9 2026).
- **Mosaicos de Ajustes rápidos y widget** para cambiar de modo sin abrir la app. Se actualizan solos, y la app ya no salta al frente tras el cambio. Interruptor nuevo: «Abrir la app al conectar el mando».
- **Pruebas pendientes** para el G9 (2025) y el G9 无极: pasar a DS5, vibración inmediata y valores de fábrica con restauración automática. Lo que funcione se desbloquea al enviar los resultados.

## 0.11.0‑beta.2 — 2026‑11‑13 (versión de prueba)

- **Los mosaicos de Ajustes rápidos se actualizan solos:** tras pasar de Android a DS5 o al revés, ya no se quedan los dos «encendidos» hasta volver a abrir el panel.
- **Widget de la pantalla de inicio** *Modo del mando G9*: tres botones (Android, DS5 y Xbox). Resalta el modo actual y se actualiza cuando el mando se conecta o cambia de modo.
- **La app ya no salta al frente** tras cambiar de modo desde un mosaico o el widget. Interruptor nuevo en **Mando → Modo de conexión**: «Abrir la app al conectar el mando» (activado por defecto). Si lo desactivas, Android sigue abriendo la app un momento para darle el permiso USB, y la app vuelve sola al fondo.
- **Pruebas pendientes** para el G9 (2025) y el G9 无极: una banda azul ofrece probar lo que aún no está confirmado en esos modelos, en un minuto:
  - pasar a DS5 y volver desde la app;
  - vibración inmediata en modo Android;
  - valores de fábrica, con restauración automática desde el respaldo.
  
  Lo que funcione se desbloquea en tu tablet **al enviar los resultados** (*Enviar y desbloquear*): deciden si se activa para todos.

## 0.11.0‑beta.1 — 2026‑11‑13 (versión de prueba)

Ideas tomadas de [Consolize](https://github.com/sudo-diego/Consolize), probadas en el G9 2026:

- **Pasar a modo DS5 desde la app** (G9 2026): DS5 es el único modo en que los juegos hacen vibrar el mando, y la app puede devolverlo a Android.
- **Mosaicos de Ajustes rápidos** *G9: Android*, *G9: DS5* y *G9: Xbox*, para cambiar de modo sin abrir la app.
- **Probar vibración en modo Android** (G9 2026): la app hace vibrar las empuñaduras ella misma, las dos o cada una.
- Documentado: mantener Home 5 s apaga el mando; A, B, X, Y o Home lo encienden.

## 0.10.1 — estable

- **G9 无极 (Wuji) totalmente soportado:** el cambio de modo se desbloquea tras las pruebas guiadas de los probadores. Ya no muestra el aviso de experimental.
- **Valores de fábrica:** en el G9 无极 ya no indica «1 sin verificar» cuando el restablecimiento funcionó. Los anillos de fábrica dependen del modelo.

## 0.10.0 — estable

Primera versión estable desde la 0.8.0. Incluye todo lo de las versiones de prueba 0.9 y 0.10 que aparecen abajo.

- **G9 (2025) totalmente soportado:** las luces y la distribución de botones se desbloquean tras las pruebas guiadas de los probadores. Ya no muestra el aviso de experimental.
- Los mensajes que nombraban el G9 2026 a cualquier mando ahora son genéricos.
- Los demás mandos Legion (G9 无极, G9 Pro, G7) siguen con soporte experimental, y el G3 solo se detecta.

## 0.10.0‑beta.4 — 2026‑11‑03 (versión de prueba)

- **Corregido: los ajustes no hacían nada en los mandos aún marcados como experimentales** (G9 (2025), G9 无极), salvo que antes se exportara un respaldo. El único aviso era la línea de estado. Ahora la app guarda el respaldo sola antes del primer cambio de cada sesión.
- **Corregido: el color de los anillos se oscurecía un poco con cada escritura** (introducido en la 0.10.0‑beta.3). Si tus anillos se ven algo más tenues o con otro tono, vuelve a poner su color.

## 0.10.0‑beta.3 — 2026‑11‑03 (versión de prueba)

Gracias a los primeros probadores (G9 无极 y dos G9 (2025)):

- **Desbloqueado tras sus pruebas guiadas:**
  - **G9 无极:** sticks, vibración, luces (con el efecto multicolor) y botones;
  - **G9 (2025):** sticks, vibración, botones y cambio de modo.
  - El resto de áreas sigue en solo lectura hasta que se verifique.
- **Correcciones de la prueba guiada:**
  - las áreas superadas se desbloquean para el mando correcto, aunque al final se quedara en modo Xbox. La prueba espera a que vuelva en modo Android para la comprobación final;
  - los anillos en multicolor o arcoíris se restauran con su color: con esos efectos el mando ignora el color enviado, así que la app lo escribe antes en fijo (puede verse un instante). Los anillos en negro tampoco «fallan» ya;
  - el paso del modo ya no se da por bueno solo cuando llegan pulsaciones de más;
  - cada mando recibe solo los pasos que admite (por ejemplo, el G7 no tiene luces, vibración ni macros).
- **Vibración:**
  - nueva tarjeta *Probar vibración*;
  - los números 0–4 quedan bajo sus marcas;
  - probado: el mando solo guarda 5 niveles (los valores intermedios se redondean hacia abajo), y los juegos solo pueden hacerlo vibrar en modo DS5.
- **Zonas muertas** con los rangos de la app oficial: interna o inicial 0–99 y externa o final 1–100, con la interna siempre por debajo de la externa (antes 0–50 y 50–100, así que un valor puesto con la app oficial no se podía restaurar).
- El servicio de accesibilidad reconoce el mando en modo DS5, donde Android añade «Sony Interactive Entertainment» a su nombre.

## 0.10.0‑beta.2 — 2026‑11‑02 (versión de prueba)

- **Prueba guiada para mandos experimentales** (G9 无极 y otros modelos Legion):
  - prueba cada ajuste paso a paso: escribe un valor de prueba, lo relee, te pide comprobarlo (o detecta el botón solo) y vuelve a poner tu valor;
  - antes guarda un respaldo, y al final lo compara todo con él;
  - las áreas que pasan se desbloquean en tu tablet, y los resultados se envían con un toque.
- El actualizador acepta etiquetas de versión con guiones tipográficos.

## 0.10.0‑beta.1 — 2026‑11‑02 (versión de prueba)

Incluye todo lo de la 0.9.0‑beta.2, que no llegó a publicarse firmada.

- **Actualizador integrado:** busca en GitHub Releases de este repositorio (con el botón, o al abrir la app si lo activas; desactivado por defecto), descarga la APK, verifica su SHA‑256 y su firma, y la instala con la confirmación de Android. Las betas son opcionales.
- **Familia Legion en solo lectura:** se detectan el G9 (2025), el G9 Pro, el G7 y el G3. Cada uno solo recibe los comandos que la app oficial declara para él, y las secciones que no tiene dicen «No disponible en este mando» (por ejemplo, el G7 no tiene luces, vibración ni macros, y solo L4/R4). El G3 solo se detecta.
- **Seguridad:** nunca se abre un mando en modo de actualización de firmware (DFU), y la consola hex no puede enviar comandos fuera de la lista del modelo conectado.
- **Jack de auriculares** documentado: solo funciona en modo Android, y su volumen lo limita el mando.
- **Diagnóstico más completo:** descriptores de las interfaces USB y dispositivos de audio de Android (para soportar mandos nuevos y revisar el jack de auriculares).

## 0.9.0‑beta.2 — no publicada (incluida en la 0.10.0‑beta.1)

- **Nuevo aspecto:** Material 3 Expressive con los colores de tu fondo de pantalla (Material You), siempre oscuro. Menú lateral como el de la app oficial: Botones, Sticks, Gatillos, Vibración, Luces, Mando, Prueba y Avanzado.
- **Zonas muertas con un deslizador de dos tiradores** (interna–externa, inicial–final), como en la app oficial.
- Dibujo del mando con lo que tiene asignado cada botón trasero; efectos de luz con botones conectados.
- **Restaurar respaldo** en un botón flotante en cada sección. *Vigilar cambios* y *Exportar respaldo JSON* pasan a **Avanzado**, con la lectura en crudo y la consola hex.
- **Rodea para buscar** con Vista + R3 o desde el asa (gesto simulado de la barra de navegación; solo con navegación por gestos).
- **Enviar diagnóstico:** desde la app, con vista previa exacta de lo que se envía, contacto opcional (Reddit, Telegram o correo) y sin el ID de chip. Es el único uso de internet, y solo al pulsar Enviar ([política de privacidad](PRIVACIDAD.md)).
- **Home como destino de un botón trasero:** el botón envía al instante la tecla Guide/Home del mando, así que un launcher puede vincularla (p. ej. el menú de acceso rápido de DroidDeck).
- **Prueba en vivo a pantalla completa:** el mando ya no mueve el foco de la app mientras pruebas. Mantén **Home** unos 2 segundos para salir (o usa el gesto Atrás).
- **Usar la tablet con el mando puesto:** servicio de accesibilidad opcional con combinaciones del mando (mantener Vista + Y/X/LB/A/B/RB: notificaciones, ajustes rápidos, recientes, inicio, atrás, asa) y un asa en pantalla como la del lápiz. Solo actúa sobre las teclas del G9 y no lee la pantalla.

## 0.8.0 — 2026‑11‑01

- **App bilingüe:** inglés y español según el idioma del sistema. En Android 13+ se puede elegir el idioma solo para la app (*Ajustes → Apps → G9 Control → Idioma*).
- **Icono propio** (adaptativo, con versión monocroma para los iconos temáticos).
- Las etiquetas se traducen al mostrarlas, así que un cambio de idioma se aplica sin reiniciar la app.
- **Privacidad:** los perfiles ya no incluyen el ID de chip del mando, así que se pueden compartir sin él. Los respaldos sí lo conservan.