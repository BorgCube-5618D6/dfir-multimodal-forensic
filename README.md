# dfir-multimodal-forensic
DFIR Multimodal Forensic Intelligence v4.2 Herramienta de triaje forense local (imagen, vídeo, audio y archivos). Corre en el navegador, sin servidor ni conexión a red.  SHA-256 del HTML: 24a7ebd27083cc7a371bc15817ebcd24b905d64c012fbf286718bdbe5f16d06f  Licencia: GPL-3.0-or-later. Sin garantía. Ver README para limitaciones.
# DFIR · Multimodal Forensic Intelligence

Herramienta de **triaje forense** de evidencia digital (imagen, vídeo, audio y archivos en general) que funciona **100 % en el navegador**, en un solo archivo HTML. No instala nada, no necesita servidor y no envía datos a ninguna parte.

> **Versión:** 4.2 · **Licencia:** GPL-3.0-or-later · **Idioma de la interfaz:** español

## Para qué sirve

Ayuda a revisar rápidamente una evidencia, documentar lo que se hizo y dejar un informe verificable. **No autentica ni atribuye el origen de un contenido y no detecta contenido sintético.** Sus indicadores son heurísticos: la ausencia de alertas no prueba autenticidad, y una alerta no prueba manipulación.

## Privacidad

- Todo el análisis se hace localmente. La página bloquea las conexiones de red con una política de seguridad de contenido (`connect-src 'none'`).
- Los archivos originales **no se modifican**; el análisis trabaja sobre copias en memoria.
- Nada se guarda en el navegador: al cerrar o recargar la página se pierde todo lo no exportado.

## Uso

1. Descarga `DFIR_Multimodal_Forensic_Intelligence_v4.2.html` y ábrelo en un navegador moderno (probado en Chromium).
2. Escribe el **número de caso** y el **nombre del examinador** antes de ingresar evidencia. Quedan registrados en la bitácora.
3. Pulsa **＋ EVIDENCIA** o **＋ CARPETA**, o arrastra archivos a la página.
4. Revisa cada evidencia con las pestañas y el panel de análisis; clasifícala y añade notas.
5. Exporta con **INFORME HTML / PDF** y **JSON FIRMADO**.

Para obtener un PDF: abre el HTML exportado y usa *Imprimir → Guardar como PDF*.

## Funciones

**Custodia e integridad**
- MD5, SHA-1 y SHA-256 al ingresar, calculados por tramos (sirve para archivos grandes) y re-verificables.
- Bitácora encadenada: cada entrada incluye el hash de la anterior, lo que permite detectar ediciones posteriores.
- Listas de hashes propias (alerta o archivos conocidos, por ejemplo una exportación de NSRL) en TXT o CSV con MD5, SHA-1 o SHA-256. No hace consultas en línea.
- Verificación de un informe JSON ya exportado (firma y cadena de la bitácora).

**Estructura y contenido**
- Detección de tipo por firma binaria y comparación con el tipo declarado.
- Detección de datos después del final lógico del archivo (PNG, JPEG, WAV, WEBP, AVI, MP4/MOV, HEIF/AVIF), con opción de extraer el recorte.
- Escaneo de firmas embebidas y entropía global.
- Visor HEX, búsqueda (texto, UTF-16LE o bytes hex) y exportación de cadenas ASCII/UTF-8 y UTF-16LE.

**Imagen:** visor con zoom, contraste, brillo y rotación; ELA, residuo local, bordes, crominancia y búsqueda de bloques repetidos; lectura de EXIF básico; notas ancladas a un píxel.

**Vídeo:** reproducción, extracción de fotogramas con luminancia por muestra y notas ancladas a un segundo.

**Audio:** análisis de nivel, clipping, silencio y canales idénticos; espectrograma por canal con zoom; notas ancladas a un tiempo. Los WAV PCM se leen por tramos sin remuestrear.

**Cronología multifuente:** une las fechas declaradas por el sistema de archivos, EXIF y contenedores MP4/MOV con logs CSV importados. Señala incoherencias temporales.
- Las fechas sin zona se interpretan en la zona elegida (por defecto, la del navegador). Hay más de 50 zonas de México y Latinoamérica, y se pueden escribir otras zonas IANA o desfases fijos.
- Se aplican las reglas de horario de verano vigentes en cada fecha. La zona usada se anota en el informe.

## Informes

- **JSON firmado:** firma ECDSA P-256 sobre JSON canónico, con la clave pública y su huella.
- **HTML:** versión legible con capturas, notas, hallazgos, cronología y bitácora. Incluye el SHA-256 del JSON que se genera junto con él.
- Anota **fuera de la herramienta** el SHA-256 del informe y la huella de la clave. La firma se genera con una clave creada en el navegador en cada sesión: evidencia alteraciones posteriores, pero no sustituye una firma de identidad ni un sellado de tiempo.

## Limitaciones

- Las fechas de archivos y metadatos son declaradas y pueden falsificarse.
- ELA, residuo local, crominancia y bloques repetidos son ayudas visuales y no concluyen por sí solos; tienen falsos positivos y negativos.
- La bitácora encadenada no impide rehacer la cadena completa.
- Si el navegador no puede decodificar un códec, no hay vista previa; hashes, HEX y cadenas siguen funcionando sobre el original.
- Los formatos que el navegador no muestra (por ejemplo HEIC en algunos navegadores) se analizan solo a nivel de estructura.

## Validación

Esta versión se probó en Chromium con archivos sintéticos: duplicados con listas de hashes, MP4 truncados, AVI de varios bloques, zonas con cambio de horario, exportación y verificación de la firma. **No se ha probado en Firefox ni Safari, ni con muestras reales de casos.** Antes de usarla en un peritaje, valídala con muestras conocidas y conserva el registro de esa validación.

## Contribuir

Los errores y propuestas son bienvenidos mediante *issues* o *pull requests*. Al ser GPL, las versiones modificadas que se distribuyan deben publicarse bajo la misma licencia.
