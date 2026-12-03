# Meteoritos en Atacama

**Módulo 03 · Unidad 3: Interfaces Gráficas** (escena 3D y realidad virtual con A-Frame)  
Taller de Diseño de Interfaces · Universidad Adolfo Ibáñez · 2026 · Prof. Jorge Forero  
**Autor:** Pedro Claro

▶️ **Jugar:** https://pclarow.github.io/aframe-cielo/  
🎬 **Video demostrativo:** https://pclarow.github.io/videos-proyectos/videos-livianos/meteoritos-en-atacama.mp4  
📁 **Portafolio:** https://pclarow.github.io/Portafolio-Pedro-Claro/

## Descripción

Estás de noche en el desierto de Atacama, con cielo estrellado, cerros y un observatorio. Desde el cielo caen meteoritos encendidos y tienes un bate en la mano: hay que batearlos antes de que se estrellen.

- **Experiencia abordada:** moverse con el cuerpo dentro de una escena 3D; en realidad virtual se batea moviendo el brazo de verdad.
- **Público / contexto:** juego corto para jóvenes y adultos, en el navegador o con anteojos de realidad virtual (probado en Meta Quest 2), inspirado en el cielo del norte de Chile.

## Objetivos

- Construir una escena 3D con A-Frame (cielo, terreno, luz y objetos).
- Programar componentes propios para la lógica del juego.
- Llevar la misma experiencia a realidad virtual con controles en las manos.

## Cómo se juega

- **Mirar:** arrastrar el mouse (o mover el celular).
- **Batear:** clic, toque o barra espaciadora cuando el meteorito esté cerca y frente a ti.
- Golpe normal: +1. Golpe al centro: ¡jonrón! +3.
- Si un meteorito toca el suelo deja un cráter y pierdes una vida (hay 3).
- Cada golpe sube la dificultad.
- **Explosiones:** si un meteorito bateado pasa cerca de uno que cae, explotan los dos (+2).

### Con anteojos de realidad virtual (Meta Quest 2)

1. Abrir la página en el navegador del visor y tocar el botón **VR**.
2. El juego empieza después de una cuenta de 3 segundos.
3. Hay un bate en cada mano: **se batea moviendo el brazo**, sin apretar botones. El control vibra al golpear.
4. Al perder, empieza una nueva partida en 10 segundos (o al tiro con el gatillo).

## Tecnologías

- **A-Frame 1.5** (escena, cámara con look-controls).
- **Three.js** (meteoritos, partículas, `THREE.Line3` para el golpe en VR).
- **WebXR** (`renderer.xr.getControllerGrip`): un bate en cada control, vibración háptica.
- **Web Audio API**: golpe y choque generados con ruido filtrado.
- GitHub Pages.

## Cómo funciona

```mermaid
flowchart TD
  I["Cuenta regresiva"] --> G["Caen meteoritos"]
  G --> S{"¿Swing a tiempo?"}
  S -->|"computador: clic + ángulo de la mirada"| H["Golpe: +1 o jonrón +3"]
  S -->|"VR: velocidad del control + bate toca el meteorito"| H
  H --> X{"¿Pasa cerca de otro meteorito?"}
  X -->|"sí"| E["Explosión +2"]
  S -->|"no"| C["Cráter: -1 vida"]
  C --> F{"¿Quedan vidas?"}
  F -->|"no"| R["Reinicio en 10 s"]
  F -->|"sí"| G
```

## Proceso e iteraciones

1. **Escena base:** cielo de Atacama con 900 estrellas (componente `estrellas`), cerros y observatorio.
2. **Juego en computador:** meteoritos que caen y un bate que se mueve con la cámara; el golpe se calcula por distancia y ángulo.
3. **Prueba en Meta Quest 2:** todo aparecía estático; los meteoritos no se acercaban y el bate no se movía. Se reescribieron los controles con WebXR de Three.js, con un bate en cada mano.
4. **Prueba de juego:** no se podía volver a jugar en VR; se agregó el reinicio automático en 10 segundos.
5. **Explosiones:** primero explotaban muy seguido; se limitó a cuando los meteoritos pasan cerca.

Historial de cambios: https://github.com/Pclarow/aframe-cielo/commits/main

## Archivos

```
aframe-cielo/
├── README.md
└── index.html   escena, componentes y lógica del juego
```
