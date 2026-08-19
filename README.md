# Mi-Primer-Laberinto
INFORMACION DE LA CREACION DE MI PRIMER LABERINTO EN MI APP INVENTTOR
# 🎮 Juego de Laberinto - MIT App Inventor

## 📱 Descripción

**Juego de Laberinto** es una aplicación desarrollada con **MIT App Inventor** en la que el jugador debe controlar un personaje y encontrar la salida de diferentes laberintos.

El juego cuenta con varios niveles que aumentan progresivamente su dificultad.

El objetivo principal es llegar a la meta evitando las paredes del laberinto y completar todos los niveles.

---

## 🎯 Objetivo del proyecto

Crear un videojuego sencillo utilizando MIT App Inventor para aprender conceptos como:

* Variables.
* Condicionales.
* Eventos.
* Procedimientos.
* Movimiento de objetos.
* Colisiones.
* Temporizadores.
* Cambio entre niveles.
* Interfaz gráfica.
* Control de vidas y puntuación.

---

## 🕹️ Características

El juego incluye:

* 🎮 Personaje controlable.
* 🧱 Paredes del laberinto.
* 🏁 Zona de llegada.
* ❤️ Sistema de vidas.
* ⏱️ Temporizador.
* ⭐ Sistema de puntuación.
* 🔄 Reinicio de partida.
* 📈 Diferentes niveles.
* 🏆 Pantalla de victoria.
* 💀 Pantalla de Game Over.

---

## 🗺️ Niveles

### Nivel 1 — Fácil

El primer laberinto tiene pocos obstáculos y sirve para aprender a controlar al personaje.

**Objetivo:** llegar a la meta.

### Nivel 2 — Medio

El laberinto aumenta su tamaño y aparecen más paredes.

**Objetivo:** llegar a la meta utilizando menos tiempo.

### Nivel 3 — Difícil

El laberinto contiene caminos más complicados y menos margen para equivocarse.

**Objetivo:** completar el nivel antes de perder todas las vidas.

### Nivel 4 — Experto

El último nivel presenta el mayor grado de dificultad.

**Objetivo:** superar el laberinto final y completar el juego.

---

## 🧩 Componentes utilizados

| Componente  | Función                                   |
| ----------- | ----------------------------------------- |
| Canvas      | Área donde se dibuja el laberinto         |
| ImageSprite | Personaje                                 |
| ImageSprite | Meta                                      |
| Buttons     | Controles del jugador                     |
| Labels      | Mostrar nivel, vidas, tiempo y puntuación |
| Clock       | Controlar el tiempo                       |
| Sound       | Efectos de sonido                         |
| Notifier    | Mostrar mensajes                          |

---

## 🎮 Controles

El jugador puede utilizar cuatro botones:

```text
        ↑
      ARRIBA

← IZQUIERDA    DERECHA →

        ↓
       ABAJO
```

Cada botón modifica la posición del personaje.

---

## 🧠 Funcionamiento

El personaje comienza en una posición determinada dentro del Canvas.

Cuando el jugador pulsa un botón, se modifica la posición del personaje.

Antes de permitir el movimiento se comprueba si existe una colisión con una pared.

Si el personaje toca una pared:

1. Se reproduce un sonido.
2. Se descuenta una vida.
3. El personaje vuelve a su posición anterior.

Si el personaje llega a la meta:

1. Se comprueba el nivel actual.
2. Se suma puntuación.
3. Se pasa al siguiente nivel.
4. Se reinicia la posición del jugador.
5. Se carga el nuevo laberinto.

Cuando el jugador completa el último nivel aparece el mensaje:

> 🏆 ¡Felicidades! Has completado todos los niveles.

---

## 🔢 Variables principales

Se pueden utilizar las siguientes variables:

```text
nivel
vidas
puntos
tiempo
posicionX
posicionY
juegoActivo
```

### `nivel`

Indica el nivel actual.

Ejemplo:

```text
nivel = 1
```

### `vidas`

Indica cuántas oportunidades tiene el jugador.

Ejemplo:

```text
vidas = 3
```

### `puntos`

Guarda la puntuación obtenida.

Ejemplo:

```text
puntos = 0
```

### `tiempo`

Guarda el tiempo utilizado durante el nivel.

---

## 🧱 Lógica de movimiento

La lógica básica de movimiento puede representarse así:

```text
AL PRESIONAR BOTÓN ARRIBA

    guardar posición actual

    cambiar posición Y

    SI el jugador toca una pared
        regresar a posición anterior
        restar una vida
```

Para los demás botones se utiliza la misma lógica modificando X o Y.

---

## 💥 Colisiones

La detección de colisiones es una de las partes principales del juego.

Cuando el personaje entra en contacto con una pared:

```text
SI Jugador.ColisionaCon(Pared)
ENTONCES

    Jugador.X ← posición anterior X
    Jugador.Y ← posición anterior Y

    vidas ← vidas - 1
```

Esto evita que el personaje atraviese las paredes.

---

## 🏁 Llegada a la meta

Cuando el personaje toca la meta:

```text
SI Jugador.ColisionaCon(Meta)
ENTONCES

    puntos ← puntos + 100

    SI nivel < 4
        nivel ← nivel + 1
        cargar siguiente nivel

    SI nivel = 4
        mostrar pantalla de victoria
```

---

## ❤️ Sistema de vidas

El jugador comienza con:

```text
vidas = 3
```

Cada vez que golpea una pared pierde una vida.

Ejemplo:

```text
3 vidas → 2 vidas → 1 vida → 0 vidas
```

Cuando las vidas llegan a cero:

```text
mostrar "GAME OVER"
```

---

## ⭐ Sistema de puntuación

La puntuación aumenta al completar un nivel.

Ejemplo:

```text
Nivel 1 → +100 puntos
Nivel 2 → +200 puntos
Nivel 3 → +300 puntos
Nivel 4 → +400 puntos
```

También se puede añadir una bonificación por terminar rápidamente.

---

## ⏱️ Temporizador

El componente `Clock` permite controlar el tiempo.

Cada segundo:

```text
tiempo ← tiempo + 1
```

El valor puede mostrarse en un `Label`.

Ejemplo:

```text
Tiempo: 25 segundos
```

---

## 📈 Sistema de niveles

El nivel se controla mediante una variable:

```text
nivel
```

Al comenzar:

```text
nivel ← 1
```

Cuando se llega a la meta:

```text
SI nivel < 4
    nivel ← nivel + 1
```

Después se carga el nuevo laberinto.

---

## 🗂️ Organización del proyecto

```text
Juego-Laberinto-App-Inventor/
│
├── README.md
│
├── app/
│   ├── Laberinto.aia
│   └── capturas/
│       ├── inicio.png
│       ├── nivel-1.png
│       ├── nivel-2.png
│       ├── nivel-3.png
│       ├── nivel-4.png
│       └── bloques.png
│
├── documentacion/
│   ├── introduccion.md
│   ├── componentes.md
│   ├── niveles.md
│   ├── logica.md
│   └── instalacion.md
│
├── recursos/
│   ├── imagenes/
│   └── sonidos/
│
└── LICENSE
```

---

## 🚀 Cómo abrir el proyecto

1. Entrar en MIT App Inventor.
2. Crear o abrir un proyecto.
3. Importar el archivo `.aia`.
4. Revisar los componentes.
5. Revisar los bloques.
6. Ejecutar la aplicación utilizando el teléfono o el emulador.

---

## 📲 Prueba de la aplicación

La aplicación puede probarse mediante:

* MIT AI2 Companion.
* Emulador de App Inventor.
* Archivo APK instalado en Android.

---

## 🔧 Mejoras futuras

Algunas mejoras que pueden agregarse:

* 🔊 Música de fondo.
* 👾 Enemigos.
* 🔑 Llaves para abrir puertas.
* 🚪 Puertas cerradas.
* 🪙 Monedas.
* 🏆 Récord de tiempo.
* 💾 Guardado del progreso.
* 🌎 Más niveles.
* 🎨 Diferentes personajes.
* 🌙 Modo oscuro.
* 🥇 Tabla de mejores puntuaciones.

---

## 👨‍💻 Tecnologías utilizadas

* **MIT App Inventor**
* Android
* Programación mediante bloques

---

## 📚 Aprendizaje

Este proyecto permite practicar programación visual mediante eventos y bloques.

Los principales conceptos utilizados son:

```text
Eventos
Variables
Condicionales
Procedimientos
Colisiones
Movimiento
Temporizadores
Niveles
Puntuación
Interfaz gráfica
```

---

## 🏆 Resultado esperado

El jugador debe poder comenzar una partida, superar los diferentes laberintos y finalmente recibir un mensaje indicando que ha completado todos los niveles.

```text
🎮 INICIO
   ↓
🗺️ NIVEL 1
   ↓
🗺️ NIVEL 2
   ↓
🗺️ NIVEL 3
   ↓
🗺️ NIVEL 4
   ↓
🏆 ¡JUEGO COMPLETADO!
```

---

## 📄 Licencia

Este proyecto puede utilizarse con fines educativos y de aprendizaje.
