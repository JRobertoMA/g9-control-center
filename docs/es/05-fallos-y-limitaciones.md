# Fallos del firmware y limitaciones

[English](../05-firmware-issues-and-limitations.md) · **Español**

Comportamientos anómalos encontrados con el firmware 0.10 (GCM 2.8). G9 Control los tiene en cuenta; cualquier otra herramienta que hable GCM con este mando debería hacerlo también.

## Macros de más de 11 eventos

El mando admite 12 eventos repartidos en dos paquetes (`01` con 11 y `FF` con el último), pero:

1. **El acuse del último paquete es defectuoso:** `53 FF 0A 03 00 32`, que son los primeros bytes de la petición, sin checksum válido.
2. **El mando se cuelga ⚠️.** Después de leer una macro de varios paquetes, la siguiente lectura de eventos (`53 FE`), del mismo botón o de otro, no recibe respuesta, y **unos 16 segundos después el mando se reinicia** (se desconecta y vuelve a conectarse). Leer la macro hasta el final no lo evita. Solo se arregla reiniciando el mando (desconectar y conectar). Las demás consultas siguen funcionando mientras tanto.
3. Una escritura acusada justo antes del cuelgue **puede no guardarse**.

En las pruebas no se perdió la configuración en ninguno de los reinicios.

**Lectura de varios paquetes:** pedir el paquete n devuelve el n+1 (`53 FE … 00` → paquete `01`; `53 FE … 01` → paquete `FF`).

**Recomendación:** usar macros de **11 eventos como máximo** (un solo paquete, índice `00`). Si una macro de varios paquetes ya existe (por ejemplo, creada con la app oficial), léela una vez y no vuelvas a enviar `53 FE` hasta reconectar el mando. Después bórrala con `53 FC`.

## Checksum +1 en el remapeo de un botón con macro

La lectura del remapeo de un botón que ejecuta una macro llega como `1F 00 <botón> FF FF <sum8 + 1>`. Por ejemplo, `1F 00 03 FF FF 21` cuando la suma da `20`. Si se exige el checksum correcto, esa respuesta se descarta y la lectura falla. Hay que aceptarla como caso especial.

## El color de los anillos se redondea

Al guardar un color, el mando lo redondea hacia abajo (H 179 → 178, B 25 → 24), y cada reescritura con el valor leído lo oscurece un poco más. Para obtener un valor exacto, escribe el objetivo más la diferencia observada. Verifica con una tolerancia de ±2.

## Byte 10 de los anillos

Con **Fijo** y **Respiración**, el mando ignora la escritura de ese byte (la app oficial lo llama “brillo”), y solo el restablecer de fábrica lo cambia (a 128). Ahí, el brillo real es la B del color.

Con **Arcoíris** (`04`), el byte 10 **se guarda y regula el brillo**: `FF` es el máximo, `20` se ve claramente más tenue, y M + stick izquierdo ↑↓ lo cambia sin tocar la B (comprobado en el G9 2026, 2026‑12‑05; lo encontró en el firmware quien abrió el [issue #2](https://github.com/JRobertoMA/g9-control-center/issues/2)). Para devolver el byte 10 a un valor, escríbelo primero con Arcoíris y después cambia el efecto (desde la 0.11.8, la restauración de G9 Control lo hace sola).

`00` apaga el arcoíris; `03` todavía se ve, tenue. Desde la 0.11.5, G9 Control lo cambia con el deslizador **Brillo** cuando está elegido Arcoíris (1–100 %).

Otros modelos, según la lectura de su firmware que hizo la misma persona (sin probar en los mandos): el **G9 (2025)** (0.48) se comporta como el 2026, y G9 Control le activa el deslizador desde la 0.11.6. En el **G9 无极** (0.09), el byte 10 regularía el brillo del Arcoíris y también el de su efecto multicolor extra (FLOW, `03`). Dos probadores lo confirmaron con las **Pruebas pendientes** de G9 Control 0.11.7, y desde la 0.11.8 el deslizador regula los dos efectos en cualquier G9 无极.

## El valor de modo “DS5” lleva a Xbox

`08 02 07 01 08 01`, el valor que otros mandos GameSir usan para DS5, pone el G9 2026 en **modo Xbox**. El valor 11 (X‑INPUT) se rechaza. No hay forma conocida de pasar de Android a DS5 directamente. Desde Xbox no hay canal de configuración: la vuelta es con Vista + Menú.

## Submodo GAME_HUB

La app oficial pone el submodo `03` (GAME_HUB) cada vez que se conecta. En ese submodo el mando envía además **su estado de entrada por el canal de configuración** (paquetes de 64 bytes que empiezan por `43`). Hay que ignorarlos o volver al submodo `01` con `08 02 07 01 01 01`.

En GAME_HUB, un **botón trasero asignado a Home** pierde las pulsaciones cortas. Si se mantiene, el mando envía una pulsación de Home de 1,5 s fijos, dure lo que dure (comprobado en el G9 2026, 2026‑12‑05). En el submodo `01` llegan todas con su duración real. El submodo no se guarda: **al desconectar el mando y volver a conectarlo**, vuelve al `01`. Desde la 0.11.5, G9 Control avisa cuando lee el submodo `03`.

## El aviso de modo depende de la luz del Home

El parpadeo de color que indica el modo (verde Xbox, blanco DS5, azul Android) sale por el LED del Home. Con la **saturación y el brillo del Home bajos**, ese aviso **no se ve**: el LED se queda apagado al cambiar de modo, aunque el cambio se produce. Sube la saturación y el brillo del Home si quieres ver el aviso ([luz del Home](03-ajustes.md#luz-del-home-05-08)).

## Jack de auriculares

Probado con tres auriculares distintos:

| Modo | Auriculares |
|---|---|
| **Android** | ✅ Funcionan: Android ve el mando como unos auriculares USB (salida y micrófono) |
| Xbox | ❌ Sin sonido: el mando no ofrece audio; suena la tablet |
| DS5 | ❌ Sin sonido en la tablet: el mando ofrece una salida estéreo normal, pero Android la descarta (`hasOutput: false`), seguramente porque no usa la salida de audio de los mandos de Sony. En un móvil con Android 13 sí suena |

**Volumen** (actualizado el 2026‑12‑05): el 2026‑11‑02 sonaba bajo incluso con Android al máximo. El 2026‑12‑05 suena fuerte en la misma tablet (ZUI 18.0.12.187), tanto con hub como conectado directamente. La tablet y los auriculares eran los mismos los dos días, así que se desconoce la causa de aquel volumen bajo. Leído con root en otro móvil, el volumen USB propio del mando ya está casi al máximo (145 de 147, −1,3 dB), así que el mando no lo limita.

- Home + cruceta ↑/↓ solo envía teclas de volumen normales a Android.
- La app oficial no tiene ningún comando de audio.

## La app oficial puede sobrescribir la configuración

Usar “Restore default” en la app oficial devuelve el mando a los [valores de fábrica](03-ajustes.md#valores-de-fábrica) sin más aviso. Si alternas entre apps, guarda antes un respaldo o un perfil.

## Limitaciones del mando

| Función | Estado |
|---|---|
| Dos teclas a la vez en un botón trasero (por remapeo o macro) | ❌ No soportado |
| Turbo | Solo con los botones del mando; no se puede leer ni escribir |
| Calibración | Solo con los botones del mando (Vista + Menú + Home) |
| Giroscopio | No tiene |
| Vibración de los gatillos | No parece tener motores en los gatillos |
| Interruptores de recorrido de los gatillos | Mecánicos; no se pueden leer |
| Tipo de entrada (`08 03`), asignación con turbo (`56`) | No responden |
| Comando `15` (“restaurar configuración”) | Formato desconocido; no se usa |
| Apagar el mando a voluntad | ❌ No hay orden de apagado; el comando de tiempo de reposo (`26`) no responde; cortar la alimentación USB requiere root. Se duerme tras 10 minutos sin uso. Sí puedes apagar sus luces (anillos en «Apagado», Home al mínimo) |
| Actualización de firmware | Fuera del alcance de este proyecto |

## Avisos conocidos

- **G9 (2025), anillos de luz:** un probador vio encendidos solo los LEDs del lado izquierdo cuando la app puso los dos anillos en rojo fijo, aunque el mando indicó que había guardado el rojo en los dos. Los anillos de otro probador funcionaron bien. Aún no se conoce la causa.
- **G9 (2025), sin probar aún:** *Valores de fábrica*. Si indica que los anillos no se verificaron, puede que el restablecimiento sí funcionara: la app compara con los valores de fábrica del G9 2026. Exporta antes un respaldo.
- **Puertos USB‑C de la tablet:** solo uno lleva datos a la vez. En una Y700 Gen5, con una memoria USB en el puerto de alta velocidad, el mando conserva la corriente pero desaparece del USB, sea cual sea el que se conectó primero. Al quitar la memoria, el mando vuelve solo. Un usuario indica lo mismo en una Gen3. Parece un límite de la tablet, y la app no puede cambiarlo.
