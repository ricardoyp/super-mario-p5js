# 🍄 Super Mario Bros con p5.js

Juego de plataformas inspirado en Super Mario Bros, programado desde cero en JavaScript con [p5.js](https://p5js.org/). Tiene tres niveles, tres dificultades, dos personajes y un combate final contra Bowser.

### ▶️ [Jugar ahora](https://ricardoyp.github.io/super-mario-p5js/)

<img width="640" src="https://github.com/ricardoyp/marioGame-Proyect2/assets/145460649/a1566434-b272-42ab-8d2f-dab929cda67b" alt="Pantalla del juego">

---

## 🎮 Cómo se juega

1. Escribe tu nombre y elige la dificultad: **Easy**, **Normal** o **Hard**.
2. Elige personaje: pulsa **1** para Mario o **2** para Luigi.
3. Supera los tres niveles sin perder tus 3 vidas.

| Nivel | Objetivo |
|---|---|
| 1 · Bloques sobre el fuego | Salta entre bloques en movimiento y consigue **10 monedas** 💰 |
| 2 · Río de lava | Esquiva las bolas de fuego y **llega al castillo** 🏰 |
| 3 · Castillo de Bowser | Sube a la nube y **derrota a Bowser** a bolas de fuego 🦖 |

Si ganas, la partida vuelve a empezar con una dificultad más.

### Controles

| Tecla | Acción |
|---|---|
| ← → | Moverse |
| ↑ | Saltar |
| Espacio | Disparar (nivel 3) |
| Enter | Reiniciar tras ganar o perder |
| 0 | Silenciar la música |

---

## 📸 Capturas

<p>
  <img width="400" src="https://github.com/ricardoyp/marioGame-Proyect2/assets/145460649/44d2e438-cf41-4480-9a8c-03535b262e4e" alt="Captura del juego">
  <img width="400" src="https://github.com/ricardoyp/marioGame-Proyect2/assets/145460649/8f9ce144-0b08-418b-9f46-7e970455e633" alt="Captura del juego">
</p>
<p>
  <img width="400" src="https://github.com/ricardoyp/marioGame-Proyect2/assets/145460649/81376eee-415b-4526-a03b-43564deb75d3" alt="Captura del juego">
  <img width="400" src="https://github.com/ricardoyp/marioGame-Proyect2/assets/145460649/ca065b91-a550-480e-a93d-44b56aa4d576" alt="Captura del juego">
</p>

---

## 🛠️ Tecnologías

- **JavaScript** (ES6) con **programación orientada a objetos**: clases para el personaje, los bloques, las monedas, las nubes, el fuego y los ataques
- **p5.js 1.8**: dibujo en canvas, bucle de juego y detección de colisiones
- **p5.sound**: música y efectos de sonido
- **HTML y CSS**: pantalla de inicio y selección de dificultad

## 📁 Estructura

```
├── index.html      # Pantalla de inicio y canvas
├── sketch.js       # Bucle principal, niveles y controles
├── Character.js    # Mario, Luigi y Bowser: movimiento, vidas y colisiones
├── class.js        # Bloques, tubería, fuego, monedas, nubes y ataques
├── style.css
├── imgs/           # Sprites y fondos
└── sounds/         # Música y efectos
```

## 🚀 Ejecutarlo en local

```bash
git clone https://github.com/ricardoyp/super-mario-p5js.git
cd super-mario-p5js
npx serve .
```

Abre la dirección que te indica la terminal. Hace falta un servidor local porque el navegador no deja cargar las imágenes y los sonidos si abres `index.html` con doble clic.

---

Proyecto hecho por [Ricardo Yáñez](https://github.com/ricardoyp) durante el bootcamp de desarrollo web (noviembre de 2023). Mario, Luigi y Bowser son marcas de Nintendo; este es un proyecto de aprendizaje sin ánimo de lucro.
