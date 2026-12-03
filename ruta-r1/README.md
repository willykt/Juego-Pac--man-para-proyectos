# Huella · Preparación para residencias médicas (antes Ruta R1)

La app publicable está en la carpeta [`huella/`](../huella) y está en línea en https://huella-r1.netlify.app. Netlify la publica directamente desde GitHub (directorio de publicación `huella`, sin comando de compilación); también se puede subir arrastrando la carpeta en *Deploys*.

- `huella/index.html`: la app, con la portada, la Dra. Luna y la versión gratuita.
- `huella/banco/`: el banco completo en paquetes cifrados (AES-GCM) y su índice `manifest.json`. Solo se abren con un código de acceso válido.
- `huella/ajustes.json`: precios, cupos de fundador, llave Bre-B y WhatsApp.
- `huella/hospital3d/` (personajes 3D), `huella/voz/` (voces del paciente, la enfermera y Luna) y `huella/cartillas/` (PDF imprimibles): se descargan solo cuando se usan.
- La herramienta de administrador (códigos y carga de preguntas) **no está en este repositorio** porque contiene las llaves privadas.

![Atlas 3D](../huella-atlas-corazon.png)

## Novedades de Huella
- **Portada** con la propuesta de valor, un caso de prueba interactivo, niveles, planes, pasos de pago y preguntas frecuentes.
- **Dra. Luna**, la mascota (una cocker spaniel), acompaña el estudio y sube de nivel contigo: Estudiante, Interna, Rural, Residente R1, R2, R3 y Especialista.
- **14 especialidades y 1323 casos**: se agregaron Cardiología, Infectología, Neumología y Gastroenterología y hepatología (80 casos cada una), priorizadas según el peso de cada área en los exámenes de residencia colombianos.
- **Huella Completa**: pago con Bre-B (QR o llave) y comprobante por WhatsApp; el acceso se activa con un código firmado (ECDSA P-256) ligado al dispositivo, o con un enlace de activación.
- **Banco fuera del HTML**: las preguntas se cargan desde `banco/` y se guardan en IndexedDB; en localStorage solo queda el progreso. Agregar preguntas no cambia el enlace.
- Edad opcional en el registro y exámenes de varios países en el objetivo.

## Novedades v4: Mundo Huella
- **Cartillas interactivas** (en *Temas*): 43 lecciones cortas tipo historias, al menos una por especialidad, con conceptos, tablas, algoritmos, mnemotecnias, perlas y trampas, y retos (verdadero o falso, opción única, ordenar pasos, emparejar, completar y tarjetas para voltear). Al terminar, Luna da estrellas y experiencia y ofrece practicar preguntas del tema. Cada tema del banco tiene además un *Repaso exprés*.
- **Hospital virtual 2.0**: 26 pacientes en 7 áreas (Urgencias, Sala de partos, Pediatría, Trauma y cirugía, Toxicología, Cuidado intensivo y Consulta externa). Monitor en vivo con ECG, pletismografía y respiración; signos vitales que empeoran si no se actúa y mejoran con el manejo correcto; interrogatorio, examen físico, más de 50 paraclínicos con tiempo y costo en pesos, más de 90 tratamientos, ECG de 12 derivaciones, diagnóstico y destino. Informe final con puntaje, estrellas, acciones clave, decisiones dañinas, costo y perlas. Modo guiado, modo reto y *Turno de 3 pacientes*.
- **Juegos**: Palabra del día (para compartir), Triage relámpago (Resolución 5596 de 2015), Diagnóstico en 5 pistas, Verdadero o falso en 60 segundos, Parejas y Ordena el algoritmo.
- **Misión del día** en *Hoy*, **logros**, experiencia que sube el nivel de Luna y resultados para compartir por WhatsApp.
- El contenido se escribe en archivos de texto simples (`build/content/`) y se compila con `build/hl/make_mundo.js`; las cartillas y casos premium viajan cifrados en `huella/banco/cartillas.bin` y `huella/banco/hospital.bin`.

## Funciones

### Atlas 3D con anatomía real
- **331 estructuras reales** derivadas de resonancia (BodyParts3D), simplificadas y empaquetadas dentro del HTML.
- **8 modelos**: corazón y grandes vasos (con coronarias, venas cardíacas, válvulas y músculos papilares), encéfalo (giro por giro, núcleos, ventrículos, tronco y cerebelo), tórax (lóbulos pulmonares, árbol bronquial, caja torácica, diafragma), abdomen (vísceras, riñones, vasos), cráneo (huesos, dientes y encéfalo opcional), mano y muñeca, vía visual y un bloque de piel esquemático con melanoma.
- **Renderizado realista**: materiales físicos de tejido húmedo (barniz, brillo, microrrelieve), iluminación de estudio, sombras suaves y oclusión ambiental (modo calidad alta).
- **Herramientas**: etiquetas, rayos X, corte coronal/sagital/axial (muestra cavidades y válvulas), despiece, colores didácticos, aislar, ocultar o hacer transparente cada estructura, opacidad por grupo, vistas anatómicas, autorrotación, captura de pantalla y pantalla completa.
- **Correlación clínica** para cada estructura (y por cámara en la pared cardíaca).
- **Quiz 3D**: "Señalar" e "Identificar" con mejor marca guardada.
- **"Ver en Atlas 3D"** desde la explicación de preguntas con imagen (ECG, TAC, radiografías, fondo de ojo, piel).
- Importación de modelos propios **OBJ, STL y GLB/GLTF** (se procesan en el dispositivo).

### Arena: salas sin Firebase (como en Lunami)
- Crea una sala y comparte el **código de 6 caracteres**; sin cuentas ni configuración.
- Dos caminos a la vez: **conexión directa** (WebRTC con PeerJS) y **relevo MQTT público cifrado** (AES-GCM con clave derivada del código; EMQX, HiveMQ y Mosquitto) cuando el directo no conecta.
- El anfitrión es la fuente de verdad: chat de espera, cronómetro sincronizado, respuestas, resultados y reanudación si alguien recarga la página.
- Firebase queda solo como opción avanzada.

### Imágenes clínicas reales
- Las ilustraciones simuladas se reemplazaron por **imágenes reales con licencia libre** (Wikimedia Commons): ECG de IAM inferior y de hiperpotasemia, TAC de hematoma epidural y subdural, neumoperitoneo, fractura de Colles, signo del campanario, oclusión de la arteria central de la retina y melanoma. Cada imagen muestra su autor y licencia.
- Donde no había imagen real adecuada, la pregunta describe los hallazgos en el texto.

### Banco de preguntas ampliado
- **1003 casos clínicos, al menos 100 por especialidad**: cirugía general, cirugía plástica, ginecología y obstetricia, medicina interna, ortopedia, neurocirugía, toxicología, pediatría, oftalmología y dermatología.
- Casos clínicos originales con explicación paso a paso, por qué no las otras opciones, perla para memorizar, tarjeta de repaso y fuente.
- Quienes ya usaban la app reciben las preguntas nuevas automáticamente, sin perder su historial.

### Simulación clínica
- **ECG de 12 derivaciones realistas** (modelo fisiológico por derivación, papel milimetrado, tira de ritmo): IAM inferior con cambios recíprocos, hiperpotasemia con T picudas y cardiotoxicidad por tricíclicos con QRS ancho.
- **Monitor de signos vitales en vivo** en el Hospital virtual: ECG (II) con la morfología del caso, pletismografía, respiración y sonido opcional.

## Novedades v5
- **Contenido revisado con las guías vigentes (2020-2026)**: apendicitis con las escalas AIR y AAS (WSES 2020), cetoacidosis según el consenso internacional de 2024, ACV con tenecteplasa (AHA/ASA 2026), síndrome coronario agudo (ESC 2023 y ACC/AHA 2025), sepsis (Surviving Sepsis Campaign 2021), hemorragia posparto (OMS, FIGO e ICM 2025), atragantamiento (AHA 2025), xABCDE (ATLS 11.ª ed.), hipertensión (ACC/AHA 2025), quemaduras (ATLS y ABLS), litiasis (EAU), dengue (OPS 2022 y OMS 2025), anemia (OMS 2024) y tuberculosis (OMS 2022), entre otras.
- Cada cartilla y cada caso muestran **la fuente** en la que se basan, y hay un botón **«Reportar un error»** (por WhatsApp) en preguntas, cartillas y casos.
- **Hospital virtual**: pestaña de hipótesis (diagnóstico diferencial: el diagnóstico final se elige entre tus hipótesis), interconsultas a 15 servicios con respuesta del especialista, glosario al tocar los términos subrayados, pista del especialista, voz del paciente opcional y «Así lo haría un experto» en el informe.
- **Atlas 3D de cuerpo completo** con modelos de [Z-Anatomy](https://github.com/Z-Anatomy/Models-of-human-anatomy): esqueleto, músculos, corazón y vasos, sistema nervioso y sentidos, vísceras, sistema linfático y articulaciones (2 751 estructuras, el 96 % con nombre en español). Están en `huella/atlas/` y cada sistema se descarga al abrirlo.

## Novedades v6: hospital en 3D
- **Caso del infarto en 3D** (gratis): don Jorge en una sala de urgencias en 3D con personajes realistas. Respira al ritmo de su frecuencia respiratoria, cambia de color (palidez, cianosis) y de gesto según sus signos vitales, y los equipos aparecen según lo que ordenas (cánula, máscara, líquidos; monitor con ECG en vivo y reloj que avanza con el caso). El paciente y la enfermera hablan con movimiento de labios y subtítulos; hay cámaras *Sala*, *Cara* y *Monitor* (también se gira arrastrando) y un botón para volver a la vista 2D. Se descarga solo al abrir el caso (unos 2,3 MB con las voces, más el motor 3D); si el equipo no soporta 3D, el caso sigue en 2D.
- **Cartilla 2.0 del síndrome coronario agudo** (gratis): Luna la explica en audio (1 minuto), PDF para descargar o imprimir con un código QR que abre la cartilla en la app (`#cartilla/c-sca`), y al terminar lleva directo al caso de don Jorge.
- **Versión gratuita**: 3 preguntas, el caso del infarto en 3D, la cartilla del infarto, la Palabra del día y el Atlas 3D del corazón. Los 2 612 casos clínicos, las 43 cartillas, los 26 pacientes, los simulacros, las salas y los demás juegos hacen parte de Huella Completa.

## Requisitos
- El motor 3D (three.js) se descarga de `cdn.jsdelivr.net` la primera vez: se necesita internet. Sin conexión se muestra la vista 3D básica anterior.
- WebGL 2 y un navegador con `DecompressionStream` (Chrome 80+, Safari 16.4+, Firefox 113+).

## Créditos y licencias
- Imágenes clínicas: Wikimedia Commons (James Heilman MD, Frank Gaillard, Jpogi, Bill Rhodes, Ashish j29, A. Fieß et al., M.-J. F. Agbayani y E. Gonzales, National Cancer Institute) con licencias CC BY, CC BY-SA o dominio público, indicadas junto a cada imagen.
- Salas: [PeerJS](https://peerjs.com) (MIT) y brokers MQTT públicos.
- Mallas anatómicas: **BodyParts3D**, © The Database Center for Life Science, licencia [CC BY-SA 2.1 Japón](https://creativecommons.org/licenses/by-sa/2.1/jp/deed.es). Mitsuhashi N, et al. *BodyParts3D: 3D structure database for anatomical concepts.* Nucleic Acids Res. 2009;37:D782-5. Obtenidas de [Kevin-Mattheus-Moerman/BodyParts3D](https://github.com/Kevin-Mattheus-Moerman/BodyParts3D); se simplificaron, recortaron y comprimieron. Las mallas adaptadas se comparten bajo la misma licencia.
- Atlas de cuerpo completo: modelos de **Z-Anatomy** («Z-Anatomy - The libre 3D atlas of anatomy»), licencia [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es), derivados de BodyParts3D; nombres en español del archivo TA2.csv del proyecto (traducción de Carlos Torres Villar). Se convirtieron, simplificaron y comprimieron para la web, y se excluyeron el riñón y el oído interno por provenir de modelos con licencia no comercial. Detalle en [`huella/atlas/LEEME-LICENCIA.txt`](../huella/atlas/LEEME-LICENCIA.txt).
- [three.js](https://threejs.org) r169 y el decodificador de [meshoptimizer](https://github.com/zeux/meshoptimizer): licencia MIT.
- Personajes del hospital 3D: [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox), licencia MIT, adaptados para la web. Voces generadas con [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0). Detalle en [`huella/hospital3d/LEEME-LICENCIA.txt`](../huella/hospital3d/LEEME-LICENCIA.txt).
- Contenido educativo: no sustituye el juicio clínico, el estudio en cadáver ni la imagen diagnóstica real.
