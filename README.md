# 🚀 ¡Aprende Balonmano! — Infografía Interactiva PWA

Una **Aplicación Web Progresiva (PWA)** completamente interactiva, autocontenida y diseñada específicamente para jóvenes de **12 a 16 años** (Educación Secundaria). Este proyecto combina principios de diseño instruccional (Criterios de Mayer) con tecnologías web modernas para enseñar las bases del balonmano de forma lúdica y accesible.

---

## 🎯 Propósito Pedagógico y Metodología (Criterios de Mayer)

Esta infografía digital ha sido estructurada siguiendo principios multimedia avanzados para garantizar un aprendizaje óptimo y sin sobrecarga cognitiva:

1. **Principio de Coherencia**: Se eliminó todo elemento decorativo o texto largo que no aporte valor directo al aprendizaje. Cada emoji, tarjeta y color cumple una función didáctica explícita.
2. **Idea Central Única**: Todo el flujo visual e interactivo se orienta a transmitir el objetivo fundamental del balonmano: **marcar goles en la portería contraria**.
3. **Reducción Teórica (3 a 5 Datos Clave)**: La carga informativa se limita a los 4 datos esenciales del deporte (7 jugadores, 3 pasos máximos, 30 minutos por tiempo y el área restringida de 6 metros).
4. **Narrativa y Personaje-Guía**: Un carismático león animado (*Leo*) actúa como tutor virtual, generando empatía, guiando el recorrido lineal y desafiando al estudiante mediante preguntas directas.
5. **Estructura Lineal de Arriba hacia Abajo**: Sin menús de navegación complejos, permitiendo que el niño mantenga el foco en una secuencia lógica de aprendizaje mediante scroll vertical suave.

---

## 🎨 Especificaciones de Diseño y Estilo

* **Tipografía**: Combinación de fuentes sans-serif redondeadas amigables de alta legibilidad: `Baloo 2` (para títulos de gran impacto) y `Nunito` (para textos de lectura).
* **Paleta de Colores Limitada**: Uso estricto de una paleta infantil de alto contraste (Naranja `#FF6B35`, Amarillo `#FFD60A`, Azul `#1B74E4`, Verde `#2ECC71`, Rojo `#E74C3C`) sobre un fondo cálido y limpio (`#FFF9F0`).
* **Interacciones & Animaciones CSS**:
    * Mascota animada con un suave efecto continuo de salto (`@keyframes bounce`).
    * Efecto de cabeceo lúdico en burbujas de diálogo (`@keyframes wiggle`).
    * Tarjetas informativas interactivas con elevación y sombras aumentadas al hacer hover/touch (`transform: translateY(-6px)`).
    * Pasos secuenciales con desplazamiento lateral fluido (`transform: translateX(8px)`).
    * Trivia/Quiz con retroalimentación inmediata mediante cambios de color (`.correct` / `.wrong`) y actualización de accesibilidad en tiempo real.

---

## 🔧 Características Técnicas y Arquitectura

* **Autocontenido (Single-File)**: Todo el código HTML5, CSS3, JavaScript Vanilla, SVG y la configuración PWA residen en un **único archivo `.html`**, facilitando su distribución.
* **Capacidad Offline & PWA**:
    * **Web App Manifest integrado** mediante Data URI en Base64 para permitir la instalación directa en teléfonos móviles, tabletas y computadoras.
    * **Service Worker Inline** integrado mediante un objeto `Blob URL` para almacenar en caché el archivo de forma local, permitiendo que funcione **completamente sin conexión a internet** (ideal para escuelas con conectividad limitada).
* **Diseño Mobile-First**: Layout perfectamente adaptativo y responsivo optimizado desde pantallas de 375px en adelante.
* **Accesibilidad (A11y)**:
    * Objetivos de interacción (*touch targets*) con tamaños mínimos de 44x44px en todos los botones para dedos pequeños.
    * Atributos semánticos HTML5 (`<header>`, `<main>`, `<section>`, `<footer>`).
    * Uso de `aria-live="assertive"` en la trivia para lectores de pantalla.
    * Respeto a las preferencias del sistema mediante la media query `prefers-reduced-motion: reduce`.
* **Sin Almacenamiento Local**: Diseñado sin depender de `localStorage` para asegurar compatibilidad universal en sandboxes educativos y navegadores en modo incógnito.

---

## 🗂️ Estructura del Contenido

1.  **Hero**: Presentación de la mascota animada *Leo* y título con badges llamativos.
2.  **Burbuja Guía**: Mensaje directo del personaje introduciendo la temática.
3.  **Idea Central**: Destacado gigante enfocado en el concepto del **GOL**.
4.  **Datos Clave**: Grid de 4 tarjetas con las reglas fundamentales en un formato digerible.
5.  **Pasos para Anotar**: Secuencia animada de 3 pasos numerados (Avanzar, Saltar, Lanzar).
6.  **El Campo**: Gráfico vectorial responsivo (SVG nativo) que representa de forma clara las dimensiones y la zona prohibida del área.
7.  **El Portero**: Tarjeta con un borde de acento dedicado a explicar la importancia y las reglas especiales del guardián del equipo.
8.  **Quiz Interactivo**: Banco rotativo de preguntas de opción múltiple con feedback interactivo sonoro/visual para consolidar lo aprendido.
9.  **Footer Institucional**: Créditos del autor e institución.

---

## 📂 Instrucciones de Exportación e Instalación

### 1. Guardar y Ejecutar localmente
1. Copia el código fuente completo proporcionado.
2. Crea un archivo de texto en tu computadora y renómbralo exactamente a **`balonmano-ninos.html`**.
3. Haz doble clic en el archivo para abrirlo al instante en cualquier navegador web moderno (Google Chrome, Microsoft Edge, Safari, Mozilla Firefox).

### 2. Cómo instalar como Aplicación (PWA)
* **En Android (Chrome)**: Al abrir la página, aparecerá un banner amarillo en la parte inferior que dice *"¡Juega sin internet! Instala esta app en tu pantalla"*. Haz clic en el botón **Instalar**. Si no aparece, presiona los tres puntos del menú del navegador y selecciona *"Instalar aplicación"* o *"Agregar a la pantalla de inicio"*.
* **En iOS (Safari)**: Presiona el botón de **Compartir** (icono del cuadro con la flecha hacia arriba) y selecciona la opción **"Agregar a la pantalla de inicio"**.
* **En Computadora (Chrome/Edge)**: En la barra de direcciones del navegador aparecerá un icono redondo de instalación a la derecha. Haz clic en él para añadirlo como una app nativa en tu escritorio.

---

## ✏️ Personalización e Información del Autor

De acuerdo con las directrices de entrega, el pie de página (*footer*) viene preconfigurado con los siguientes datos requeridos:
* **Autor**: Paula Rivera
* **Institución**: Universidad Tecnológica del Perú (UTP)
* **Curso**: Diseño de Infografías Digitales Interactivas
* **Año**: 2026

*Nota: Si requieres modificar el nombre del autor o la institución, abre el archivo `.html` con cualquier editor de notas (como Notepad, VS Code o TextEdit), busca la etiqueta `<footer>` en las líneas finales y reemplaza los textos correspondientes.*

---
*Infografía interactiva creada con fines educativos para el desarrollo motriz y teórico del balonmano infantil.*
