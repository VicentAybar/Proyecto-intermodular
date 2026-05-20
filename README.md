# 🎹 Sampler VST3 — Proyecto Intermodular

Plugin de tipo **sampler** desarrollado en **C++** con el framework **JUCE**, en formato **VST3**.

---

## ¿Qué hace?

El plugin recibe notas MIDI desde un DAW y las convierte en audio reproduciendo muestras de audio pregrabadas, transponiéndolas al tono correspondiente. Soporta hasta **8 voces simultáneas**, lo que permite tocar acordes.

Al arrancar, carga automáticamente **8 muestras** (de C5 a C6) incrustadas en el propio binario del plugin. Cada muestra cubre un rango de notas: cuando se toca una tecla, el motor selecciona la muestra más cercana y la transpone al tono exacto.

### Parámetros

- **Decay**: controla cuánto tarda el sonido en apagarse al soltar una tecla.
- **Reverb**: añade un efecto de reverberación a la salida de audio.

Ambos parámetros son compatibles con la automatización del DAW y se guardan correctamente al cerrar el proyecto.

### Interfaz gráfica

La ventana del plugin (688 × 516 px) muestra una imagen de fondo. El sistema de colores y tipografía está definido, pero **los controles visuales (knobs, sliders) todavía no están implementados**.

---

## Estado del proyecto: incompleto

El plugin tiene las funciones de audio básicas operativas, pero no he podido terminarlo por las razones que explico a continuación.

### Dificultades encontradas

Cuando empecé este proyecto no era consciente de lo complicado que iba a ser encontrar recursos útiles en los que apoyarme. Desarrollar un plugin VST3 no es como aprender a programar con tutoriales normales: es un campo muy específico donde la documentación oficial es técnica y difícil de entender, y los tutoriales que existen en internet están orientados a cosas más simples como osciladores o filtros básicos, no a construir un sampler.

Busqué durante bastante tiempo guías, vídeos y proyectos de código abierto que me pudieran servir de referencia, pero la mayoría o eran de pago, o estaban incompletos, o directamente no explicaban lo que yo necesitaba. Hay aspectos del desarrollo de plugins, como conectar los controles visuales con el motor de audio o gestionar correctamente el hilo de audio en tiempo real, que apenas están documentados de forma accesible para alguien que está aprendiendo.

Por eso, aunque el núcleo del sampler funciona, no he podido llegar a implementar la interfaz completa ni añadir más funcionalidades.

---

## Tecnologías utilizadas

- **Lenguaje**: C++17
- **Framework**: [JUCE](https://juce.com/)
- **Formato**: VST3
