# ⚔️ Juego de Combate por Consola

Un divertido juego de rol (RPG) basado en turnos desarrollado en Python utilizando Programación Orientada a Objetos (POO).

## 🚀 Cómo jugar

1. Ejecuta el archivo principal desde tu terminal:
   ```bash
   python main.py
   ```
2. Ingresa tu nombre de jugador para iniciar la aventura.
3. Te enfrentarás a diferentes enemigos aleatorios en tu camino (Aliens, Robots y Monstruos).
4. En cada turno de combate, elige una acción escribiendo:
   * `atacar`: Para infligir daño al enemigo actual.
   * `huir`: Para escapar del combate y buscar otro camino.

## 🛠️ Tecnologías utilizadas

* **Python 3**
* Estructuras de control (`while`, `if/elif/else`)
* Módulos nativos (`random`)
* Programación Orientada a Objetos (Clases, Métodos y Atributos)

## 📁 Estructura del Proyecto

* `main.py`: El punto de entrada y la lógica principal del bucle de juego.
* `clases/`: Carpeta que contiene los módulos de los personajes.
  * `jugador.py`: Define los atributos y acciones del héroe.
  * `enemigo.py`: Define las estadísticas y el comportamiento de los monstruos.
