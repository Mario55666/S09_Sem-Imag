IconiShift · El Reto de la Marca

    PWA Gamificada de Semiótica Visual e Iconicidad
    Estilo Art Déco · Curso: Semiótica de la Imagen · UTP 2026
    Docente: Mg. Mario Quiroz Martínez

Categoría
IconiShift es una Progressive Web App (PWA) autocontenida para la enseñanza gamificada de semiótica visual aplicación al diseño y la comunicación. La guía a los estudiantes a través de 5 retoss y 4 misiones de emisión semiótica, done debene las teorías aplicación Ecode Peirce, Eco y Villafañe para, anasan y 1945-clasificador visuals en contextos contextos de peruano e internacional.
La interfaz adopte una estética Art Déco con paleta dorado-negro, tipografías Cinzel y Poiret One, elementos y elementos decorativos decorativos geos que evocan la década de 1920.
Principales Características
segment.table
Característica	Categoría
PWA Offline	Servicio Integrado Funcionamiento para sin conexión. Simulación de modo offline en el Reto III.
Registro de Equipos	Formulario de hasta 6 Entregas con campos nombre: nombre, correo, usuario institucional, carrera, grupo y rol.
5 Retos Progresivos	Cápsula del Tiempo, Laboratorio Semiótico, Calibrador de Villafañe, Galería de Análisis Externo, Síntesis Semiótica.
4 Misiones — Agencia de Inteligencia Visual	Auditoría semiótica de la marca Inca Kola aplicación tricotomía de Peirce, figuratividad, escala de Villafañe y recordedual.
Drag & Drop	Clasificación interactiva de signos (Peirce) con soporte táctil para dispositivos móviles.
Calibrador de Villafañe	Slider interactivo con 11 niveles de iconicidad visual (postales de Bratislava).
Subida de Imágenes	4 zonas de upload para análisis externo con compresión automática (JPEG, calidad 0.2, máx. 1200px).
Lupa Interactiva	Ampliación de imágenes del timeline histórico con overlay a pantalla completa.
Modales Artísticos	Contexto teórico detallado para cada época del timeline (1936-1970).
Sistema XP e Insignias	Acumulación de puntos por misión, 4 insignias desbloqueables y 3 rangos: Junior → Analista → Consultor Estratégico.
Generación con IA	Prompts predefinidos para Midjourney/DALL-E en los retos de análisis externo y branding.
Guardado Automático	Persistencia de respuestas, imágenes y progreso en localStorage.
Exportación de Datos	Botones para descarga en CSV e impresión/PDF con fondo negro y estilo Art Déco.
Reporte de Impresión	Sección oculta #printReport optimizada para impresión con fondo oscuro, tablas doradas y miniaturas.
Celebración Visual	Efectos de confeti, globos y estrellas doradas al completar retos.
Responsive	Diseño adaptado para pantallas desde 320px hasta 1920px, con optimización específica para 569px de ancho.
Audio	Botones de briefing de audio (placeholder para archivos de sonido).
Estructura de Retos y Misiones
Retos Principales

    Reto I — La Cápsula del Tiempo
    Timeline interactivo (1936-1970) con lupa y modales artísticos. Pregunta cerrada sobre figuratividad. Debate en equipo abierto.
    Reto II — El Laboratorio Semiótico
    Drag & Drop de signos visuales en contenedores Ícono, Índice y Símbolo (Peirce/Eco). Justificación teórica abierta.
    Reto III — El Calibrador de Villafañe
    Slider de 11 niveles de iconicidad (postales de Bratislava). Pregunta cerrada sobre pictogramas. Defensa del proyecto abierta.
    Reto IV — Galería de Análisis Externo
    Upload de imágenes generadas con IA (cartel publicitario + señalética urbana). Dos preguntas cerradas (Villafañe + Eco).
    Reto V — Síntesis Semiótica
    Upload de branding peruano y emojis digitales. Dos preguntas cerradas (Peirce + Eco). Dos reflexiones integradoras abiertas.

Misiones — Agencia de Inteligencia Visual (Inca Kola)
segment.table
Misión	XP	Enfoque
M1: El Escáner de Peirce	100 XP/elemento	Clasificación de 4 elementos (isotipo, logotipo, cromático, composición)
M2: El Misterio de la Forma	150 XP	Figuratividad y elipsis visual
M3: El Termómetro de Villafañe	150 XP	Escala de 9 niveles de iconicidad
M4: El Veredicto Proyectual	200 XP	Diagnósticotico + crítica de ajuste propuesta
Tecnologías Utilizadas

    HTML5 semántico cons de acuadero de acuadero
    CSS3 con variables CSS personalizadas (paleta Art Déco)
    Bootstrap 5.3.2 (CDN) — grid system y componentes base
    Bootstrap Icons 1.11.1 (CDN)
    Google Fonts: Poiret One, Playfair Display, Cinzel
    JavaScript vanilla — sin frameworks adicionales
    Service Worker inline (Blob + URL.createObjectURL)
    localStorage API — persistencia de estado
    Canvas API — comparsiones de imágenes upload
    FileReader API — lectura de archivos locales
    Clipboard API — de prompts para IA

y Uso Instalación
Requisitos

    Navegador con soporte para Service Workers (Cromo, Firefox, Edge, Safari)
    Conexión a Internet para carga inicial de recursos CDN

PWA Instalación

    El archivo de el archivo  index.htmlEn un servidor web local o hosting
    El navegador navegador automáticamente el automano manifiesto PWA
    Usuario "Agregar a pantalla de inicio" o "Instalar" desde el menú del navegador
    La app en modo standalone con fondo negro #0a0a0a

Flujo de Uso

    Registro de equipo (1-6 integrantes)
    Revisión y confirmación de datos
    Onboarding con briefing de misión
    Completar los 5 retos en orden progresivo
    Acceder a las 4 misiones de la Agencia de Inteligencia Visual
    Ascender a Consultor Estratégico al completar ≥3 misiones
    Exportar CSV o PDF del informe completo

Archivos del Sistema
Llamable
¿comun.copy

index.html          # Aplicación completa (HTML + CSS + JS inline)
├── Imágenes referencia (esperadas en ruta relativa):
│   ├── 2.png, 3.jpg, 6.png, 7.jpg, 9.jpg    # Timeline histórico
│   ├── a_1.png ... a_11.png                   # Escala Villafañe (11 niveles)
│   ├── Swoosh_Nike.jpg                        # Logo Nike
│   ├── Salida_emergencia.jpg                  # Pictograma ISO 7010
│   ├── Incacola.png                           # Logo Inca Kola
│   ├── bigBrenetAviator.jpg                   # Fallback 1936
│   ├── becomeanurse.jpg                     # Fallback 1943
│   ├── bigBoccasileVigorelli.jpg             # Fallback 1950
│   ├── bigLucCarnival.jpg                     # Fallback 1960
│   └── bigRingo.jpg                           # Fallback 1970
└── Sonidos (opcionales):
    ├── click.mp3
    ├── success.mp3
    └── celebration.mp3

Estado Global (localStorage)
La aplicación de aplicación persiste en automáticamente  localStorageBajo la clave iconishift_deco_v3_state:
¿JSON
¿comun.copy

{
  "currentScene": "scene-registro",
  "progress": 0,
  "team": [...],
  "answers": { "q1": null, "q3": null, ... },
  "uploads": { "upload1": "data:image/jpeg;base64,...", ... },
  "xp": 0,
  "badges": [],
  "m1Completed": 0,
  "m2Completed": 0,
  "m3Level": null,
  "m4Completed": false
}

API de Funciones Principales
Navegación

    goToScene(sceneId) — Transición entre escenas con animación fade-in
     startGame()— Inicia operación semiótica desde la incorporación

Registro de Equipo

     addTeamMember()— Valida y entrega
     removeMember(index)— Eliminar las integrantes
     showTeamReview()/  confirmTeam()— Flujo de revisión

Validación de Retos

     validateQ1()a  validateQ7()— Preguntas cerradas con re.
     validateVillafane()— Calibración del slider
     checkReto2Completion()— Drag & Drop (mínimo 3 aciertos)
     checkReto4()/  checkReto5()— Verificación de pares de respuestas

Misiones — Inca Kola

    selectM1Incacola(element, value, btn) — Selección en Escáner de Peirce
     validateM1()a  validateM4()— Validación de misiones con sistema XP
     updateVillafaneM3(val)— Slider de 9 niveles para Termómetro

Utilidades

     saveState()/  loadState()— Persistencia localAlmacenamiento
     saveOpenAnswer(key, value)— Guardado de textareas
    handleImageUpload(event, previewId, areaId, uploadKey) — Compresión y preview
    copyPrompt(elementId, btn) — Copia prompts para IA generativa
    printFullReport() — Generación de reporte impreso con estilo Art Déco
    exportCSV() — Descarga de datos en formato CSV separado por punto y coma
    triggerCelebration() — Efectos visuales de celebración

Paleta de Colores (Art Déco)
segment.table
Variable	Valor	Uso
--deco-gold	#d4af37	Elementos principales acentos,
--deco-gold-light	#f0d878	Hover, brillos
--deco-gold-dark	#aa8c2c	Bordes, sombras
--deco-black	#0a0a0a	Fondo principal
--deco-charcoal	#141414	Tarjetas, contenedores
--deco-cream	#f5f5dc	Texto principal
--deco-burgundy	#800020	Errores, alertas
--deco-emerald	#046307	Éxito, aciertos
--deco-bronze	#cd7f32	Advertencias, información secundaria
--deco-silver	#c0c0c0	Texto terciario, metadatos
Licencia y Atribución

    Desarrollo académico : Instituto de Diseño y Comunicación (IDC) / Universidad Tecnológica del Perú (UTP)
    Docente : Mg. Mario Quiroz Martínez
    Curso : Semiótica de la Imagen
    Año : 2026
    Framework CSS : Bootstrap 5.3.2 (Licencia MIT)
    Iconos : Bootstrap Icons 1.11.1 (MIT Licencia)
    Tipografías : Google Fonts (Licencia Abrir Fuente)

Notas Técnicas

    Compresión de imágenes : Las imágenes upload se redimensionan a 1200px de ancho y se comprimen a JPEG calidad exterior 0.2 para  localStorage(límite ~5-10 MB).
    Service Worker : Generadonidad por medio de Blob para dependencia evitas de afuse. Cachea la ruta única (./).
    Impresión : La pregunta de los medios  @media printFondo negro de la fuerza  #0a0a0ay colores poro -webkit-print-color-adjust: exact.
    ResponsiveResponsive : Punto de interrupción principal en 576px. El calibrador Villafañe usa  aspect-ratio: 813/617En móvil.
    Accesibilidad : Todos los puntos insumas etiquetas, roles ARIA implícitos en elementos semánticos, y contraste dorado-sobre-negro WCAG AA.

IconiShift · El Reto de la Marca — Restaurando el orden el semiótico, un signo a la vez.