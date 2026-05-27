🤾‍♂️ Balonmano Pro — Guía Interactiva PWA
VersionHTML5CSS3VanillaJSAccesibilidad

"Domina la cancha en 5 minutos. ¿Estás listo para el reto, crack?"

Balonmano Pro es una Aplicación Web Progresiva (PWA) interactiva, diseñada para enseñar las reglas y tácticas del balonmano a adolescentes de 13 a 18 años. Entregada como un único archivo HTML autocontenido, combina una estética moderna inspirada en e-sports con principios cognitivos de diseño instruccional.

🎯 Propósito Pedagógico
La aplicación está rigurosamente anclada en la Teoría de Mayer y los principios del Diseño Universal para el Aprendizaje (DUA):

Principio de Coherencia: Interfaz minimalista tipo Dark Mode. Se elimina todo elemento visual o textual que no contribuya directamente a la comprensión del deporte.
Principio de Segmentación: La información se divide en módulos de consumo rápido (cards, secciones delimitadas) para evitar la sobrecarga cognitiva.
Principio de Personalización: Tono de "coach virtual" que habla directamente de "tú" al usuario de forma clara y retadora, alejándose de diseños infantiles.
Principio de Contigüidad Espacial: Los textos explicativos de las dimensiones y zonas de la cancha se superponen físicamente sobre el diagrama SVG, evitando leyendas numéricas dispersas.
✨ Características Principales
Hero Section Impactante: Tipografía de alto contraste con tagline retador.
Dinámica de Juego: Layout de 2 columnas explicando el objetivo con elementos visuales interactivos.
Reglas Fundamentales (La Regla de los 3): Grid de cards limpias (3 pasos, 3 segundos, 7 jugadores, zonas).
Anatomía de la Cancha: Diagrama SVG técnico dibujado con código y etiquetas incrustadas por contigüidad.
Reto Táctico (Quiz): Evaluación dinámica con feedback inmediato y corrección constructiva basada en DUA.
Banner PWA: Notificación tipo toast nativa para instalación de la app.
🎨 Diseño Visual y Efectos Hover
La interfaz utiliza una paleta e-sports: Fondo azul oscuro (#0A192F), acentos cian neón (#64FFDA), y textos de alto contraste (#CCD6F6 y #8892B0). Se implementaron efectos avanzados mediante CSS puro:

Efecto	Implementación
4-Corner Image	Bordes animados que se expanden en las 4 esquinas del diagrama de la cancha al hacer hover.
Rotating Cube	Cubo 3D en la sección de Dinámica que rota 180° (de "ATACA" a "DEFIENDE") al pasar el ratón.
Chameleon SVG	Icono SVG que transiciona su relleno y aplica un resplandor neón al interactuar.
Same Height Cards	Grid de cartas con alturas uniformes, efecto de elevación táctil y resplandor cian en sombra.
Fade-in-up	Aparición suave de secciones usando IntersectionObserver (de translateY(20px) a 0).
🔧 Especificaciones Técnicas Estrictas
✅ Un único archivo .html (CSS en <style>, JS en <script>).
✅ Etiquetado semántico HTML5 (<header>, <main>, <section>, <article>, <footer>).
✅ Service Worker inline implementado mediante un Blob URL para funcionalidad offline.
✅ Web App Manifest embebido como <link rel="manifest"> con Data URI dinámico.
✅ Meta etiqueta theme-color definida (#0A192F).
✅ Atributos ARIA integrados (aria-label, aria-live, aria-hidden) para lectores de pantalla.
✅ Respeto a @media (prefers-reduced-motion: reduce) para deshabilitar animaciones.
✅ PROHIBIDO el uso de localStorage.
✅ PROHIBIDO el uso de librerías externas de JS (100% Vanilla JS).
✅ Áreas táctiles mínimas de 44x44px para accesibilidad móvil.
🚀 Cómo usar
Al ser un archivo autocontenido, no requiere instalación de dependencias ni servidor local.

Descarga el archivo balonmano-pro.html.
Ábrelo directamente en cualquier navegador web moderno (Chrome, Edge, Firefox, Safari).
¡Empieza a interactuar con la guía!
(Nota: Para probar la funcionalidad completa del Service Worker y la instalación PWA, el archivo debe servirse a través de un servidor HTTP local como Live Server en VS Code o python -m http.server).

👨‍🏫 Créditos del Proyecto
Diseño Instruccional y Desarrollo: Cesar Alejandro Nuñez Carranza

Herramienta interactiva desarrollada bajo lineamientos DUA y estándares de accesibilidad WCAG.