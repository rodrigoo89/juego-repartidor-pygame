# Pizza Game — Repartidor

Juego arcade 2D hecho con **Pygame**, en el que controlás a un repartidor de pizzas que debe defenderse de perros y gatos que lo persiguen por el mapa.

## Cómo se juega

- Movés al repartidor con las **flechas del teclado** (↑ ↓ ← →)
- El repartidor **lanza pizzas automáticamente** cada 1 segundo hacia el enemigo más cercano
- Cada pizza que impacta a un enemigo lo elimina y suma un punto al puntaje
- Los enemigos (perros y gatos) persiguen constantemente al repartidor; si lo alcanzan, pierde una vida (con un breve período de invulnerabilidad después de cada golpe)
- Los enemigos eliminados se reponen automáticamente para mantener la cantidad configurada en juego
- La partida termina cuando el repartidor se queda sin vidas, mostrando el puntaje final y el tiempo jugado

## Estructura del código

- `main.py` — bucle principal del juego: eventos de teclado, movimiento, colisiones, lanzamiento de pizzas y dibujado de cada frame
- `repartidor.py` — clase del personaje jugable (movimiento, vidas, invulnerabilidad)
- `perro.py` / `gato.py` — clases de los enemigos, ambas persiguen al repartidor
- `pizza.py` — clase del proyectil lanzado automáticamente
- `interfaz.py` — HUD: vidas, puntaje, cronómetro y pantalla final
- `image/` y `music/` — assets gráficos y sonoros del juego

## Cómo ejecutarlo

```bash
git clone https://github.com/rodrigoo89/juego-repartidor-pygame.git
cd juego-repartidor-pygame
pip install -r requirements.txt
python main.py
```

## Stack

Python 3.12 · Pygame

---

Proyecto desarrollado como parte del curso "Python TOTAL - Programador Avanzado en 16 días". El repositorio completo del curso está en [python-learning](https://github.com/rodrigoo89/python-learning).
