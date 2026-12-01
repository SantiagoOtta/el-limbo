# El Limbo

Juego de rol por turnos hecho en **java** con interfaz **Swing**.

Sos el Verdugo, un alma que despierta en el Limbo sin memoria. Recorrés bosques generados aleatoriamente, peleás contra Sombras de cuatro elementos y juntás recuerdos para abrir las puertas del castillo y enfrentar al Juez del Limbo.

![Combate](capturas/combate.png)

## Descargar y jugar

Necesitás tener **Java 11 o superior**. Si no lo tenés, lo podés bajar gratis desde [adoptium.net](https://adoptium.net).

1. Descargá **[el-limbo.jar](https://github.com/SantiagoOtta/el-limbo/releases/latest/download/el-limbo.jar)**.
2. Guardalo en una carpeta propia: ahí se van a guardar tus partidas.
3. Ejecutalo (doble clic en el .jar).

Si no se abre clickeando, abrí una terminal en esa carpeta y ejecutá:

```
java -jar el-limbo.jar
```

## Cómo se juega

- Cada recuerdo es una carta: **habilidades** para atacar, **personas** que te protegen, **lugares** que te curan y **traumas**, que pegan fuerte pero te cuestan vida.
- Cada elemento es débil a otro (fuego → agua → rayo → veneno → fuego): pegarle a la debilidad de un enemigo hace +50% de daño.
- Con cada recuerdo que juntás te hacés más fuerte. Las puertas del castillo se revelan a medida que recordás.
- Si morís, te disolvés: perdés un recuerdo y volvés al castillo. Sin recuerdos, la run termina.
- El mercader te vende recuerdos y el Guardián los guarda en un cofre que pasa de una partida a otra.

| El castillo | El mercader | 
|---|---|
| ![Castillo](capturas/castillo.png) | ![Mercader](capturas/mercader.png) |

## Que contiene

## Qué tiene adentro

- Herencia, clases abstractas e interfaces (`Enemigo`, `Recuerdo`, `Interactuable`).
- Patrón Composite: un grupo de enemigos se usa igual que un enemigo solo.
- Bosque generado con recursión.
- Excepciones propias para la disolución y la muerte definitiva.
- Guardado de partidas en archivos, con 3 ranuras.
- La lógica corre en un hilo aparte de la interfaz; se comunican con una `ArrayBlockingQueue`.
- Interfaz en Swing: narración que se escribe letra por letra, colores por elemento, feedback de daño.

La memoria técnica y el diagrama de clases están en [`docs/`](docs).

## Autores

Trabajo practico final de Paradigma Orientado a Objetos, Uade, 2º cuatrimestre 2026.

- Santiago Diego Otta Mendez
- Santiago Agustin Elcano
- Giuliana Cataldi
- Matías Saafigueroa