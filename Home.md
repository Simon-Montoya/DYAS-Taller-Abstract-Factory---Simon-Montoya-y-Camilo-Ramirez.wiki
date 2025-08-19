# Proyecto Diseño y Arq de Software.

Este repositorio contiene dos proyectos desarrollados como práctica de patrones de diseño en Java.  
Se aplicaron modificaciones importantes a la arquitectura original de cada sistema para mejorar la claridad, escalabilidad y separación de responsabilidades.

---

## Proyecto 1: Pizzería (PizzaMaker)

### Cambios realizados
- Creación de la interfaz **`PizzaProcess`**, que concentra los métodos:
  - `amasar()`
  - `moldear(Tamano tam)`
  - `hornear()`
- Eliminación de clases individuales para cada acción del proceso.
- Implementación de procesos concretos:
  - `PizzaProcessDelgada`
  - `PizzaProcessGruesa`
  - `PizzaProcessIntegral`
- Uso del **patrón Abstract Factory** con fábricas:
  - `PizzaDelgadaFactory`
  - `PizzaGruesaFactory`
  - `PizzaIntegralFactory`
- Creación de la clase central **`PizzaMaker`**, que funciona como orquestador principal del sistema.

### Beneficios
- Menor complejidad, ya que se eliminaron clases innecesarias.
- Flujo claro para agregar nuevos tipos de pizza.
- Facilidad de uso mediante `PizzaMaker`.

<img width="1081" height="605" alt="Captura de pantalla 2025-08-18 192218" src="https://github.com/user-attachments/assets/e6fee7ba-0e5b-4932-b479-06a463ea9d38" />

---

## Proyecto 2: Juego de Nave (GameElementFactory)

### Cambios realizados
- Creación de la interfaz **`GameElementFactory`**, que define la creación de:
  - Jugador (`Player`)
  - Balas (`Bullet`)
  - Fondos (`BackgroundRenderer`)
- Implementación de fábricas concretas:
  - `SpriteFactory`
  - `VectorFactory`
  - `ColorfulVectorFactory`
- Creación de **clases abstractas** para definir comportamientos comunes:
  - `abstract Player`
  - `abstract Bullet`
  - `abstract BackgroundRenderer`
- Implementación de clases concretas que heredan de las abstractas (ejemplo: `SpritePlayer`, `VectorBullet`, `ColorfulVectorBackgroundRenderer`).
- Introducción de **`BulletController`** para gestionar la lista de balas.
- Clase principal **`Game`**, que coordina la fábrica de elementos, el jugador, las balas y el fondo.

### Beneficios
- Separación clara de responsabilidades.
- Fácil incorporación de nuevos estilos visuales.
- Código flexible y escalable gracias al uso del patrón **Abstract Factory**.

<img width="1853" height="771" alt="Captura de pantalla 2025-08-18 222135" src="https://github.com/user-attachments/assets/c7342199-f2d3-439c-8816-e8f62ea2de22" />

---

## Créditos

- **Camilo Ramírez Fernández**  
- **Simón Montoya**  

Este trabajo se apoyó en el uso de **inteligencia artificial (ChatGPT de OpenAI)** como asistente para la documentación y estructuración del proyecto.