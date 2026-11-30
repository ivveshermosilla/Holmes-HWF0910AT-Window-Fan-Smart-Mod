# Holmes HWF0910AT Window Fan Smart Mod

| Frente después del servicio | Parte trasera después del servicio |
| --- | --- |
| ![Frente del Holmes HWF0910AT](assets/photos/09-front-after-service.jpg) | ![Parte trasera del Holmes HWF0910AT](assets/photos/10-rear-after-service.jpg) |

Modificación independiente de un ventilador doble de ventana Holmes HWF0910AT
que aún funcionaba. El proyecto reemplaza la electrónica de control original no
aislada por un controlador ESP32-S3, reproduce la secuencia del botón físico y
agrega una PWA local instalable para control, termostato, horarios, iluminación,
diagnóstico, configuración Wi-Fi y actualizaciones OTA.

Este repositorio funciona como documentación técnica y como portafolio: registra
el estado inicial incierto, la investigación, los errores encontrados, las
correcciones, las decisiones de seguridad, la integración y las pruebas.

> **Seguridad:** Este prototipo conmuta 120 VAC y no es un producto certificado.
> No debe reproducirse, energizarse ni repararse sin conocimientos de tensión de
> red, aislamiento, fusibles, distancias, encapsulado e instrumentación adecuados.
> Consulta [Seguridad](docs/safety.md).

## Resultado

![PWA móvil con la barra ON HI, ON LOW y OFF y datos de demostración](assets/screenshots/mobile-home.png)

- Secuencia original de 13 pasos y memoria volátil por pulsación larga.
- Estado OFF cada vez que se detecta una nueva conexión a VAC.
- Modos HIGH, LOW, termostato y velocidad por ángulo de fase entre 85 y 100%.
- Controles directos de encendido HI, encendido LOW y apagado en la primera
  fila de la barra. Sincronización, tema e idioma en la segunda.
- Impulso de arranque de dos segundos a máxima potencia.
- Siete indicadores direccionables sincronizados con la función real.
- Temperatura DS18B20, historial horario de siete días, timer y horario semanal/diario.
- Horarios HIGH, LOW o intermedios entre 85 y 100%, con dimmer global guardado.
- Hora recuperada por NTP tras reinicios; el fin del horario apaga el ventilador
  incluso si se encendio o ajusto manualmente durante ese tramo.
- Registro persistente de 24 horas para causas de reinicio, AC, comandos y pulsos TRIAC.
- Configuración por AP, Wi-Fi 2.4 GHz, IP fija configurable y OTA separada para
  firmware y LittleFS.
- Reconexión LAN automática e indefinida después de reinicios o apagones,
  manteniendo disponible el AP de recuperación.
- PWA bilingüe y adaptable a móvil y escritorio.

## Organización

| Ruta | Contenido |
| --- | --- |
| [`firmware/`](firmware/) | Sketch compilable y archivos LittleFS/PWA |
| [`docs/`](docs/) | Arquitectura, hardware, pines, firmware, pruebas y decisiones |
| [`assets/photos/`](assets/photos/) | Fotos seleccionadas, reducidas y sin metadatos |
| [`assets/screenshots/`](assets/screenshots/) | Capturas de la PWA instalable |
| [`assets/diagrams/`](assets/diagrams/) | Material de diagramas |

La lectura técnica recomendada continúa en [Arquitectura](docs/architecture.md),
[Hardware](docs/hardware.md), [Pinout](docs/pinout.md),
[Conexiones por módulo](docs/module-connections.md),
[Desarrollo asistido por IA](docs/ai-assisted-development.md) y
[Galería](docs/gallery.md).

## Desarrollo asistido por IA

ChatGPT y Codex se utilizaron en distintas instancias desde la investigación
inicial hasta el desarrollo, depuración y mantenimiento del firmware y de la
PWA/LittleFS. Sus respuestas se trataron como propuestas que debían cuestionarse
y verificarse, nunca como evidencia física.

Ivves decidió cada paso y contrastó el trabajo con diagramas originales,
datasheets, mediciones de continuidad y voltaje, inspección física y operación
real del ventilador. La IA no soldó, no diseñó la ubicación de componentes, no
midió distancias ni cableado, no manipuló instrumentos y no certificó el equipo.
La instalación, el cableado y el juicio final fueron humanos. Los errores de IA
que aparecieron durante el proceso se corrigieron y forman parte del registro de
ingeniería.

Los nombres y contraseñas de redes domésticas, MAC, rutas locales y GPS de las
fotos fueron eliminados. El código conserva credenciales iniciales genéricas
documentadas; deben cambiarse antes de usar el equipo fuera de una LAN confiable.

Código y documentación original: [licencia MIT](LICENSE). Las fotos y capturas
conservan copyright de Ivves. Holmes pertenece a su respectivo titular; este
proyecto no está afiliado, patrocinado ni respaldado por Holmes.
