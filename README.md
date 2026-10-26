# Práctica 2 – Pinball en Unreal Engine 5.8

Proyecto de la asignatura *Dispositivos y formatos*: un salón recreativo en primera persona con una máquina de pinball jugable.

## Cómo jugar

1. Pulsa **Play** en el nivel `GameArcade/Scenes/Arcade`.
2. Camina con **WASD** hasta colocarte delante del pinball. Al entrar en la caja `TriggerPosses` el jugador **posee la máquina** y la cámara cambia a la vista del pinball.
3. Controles del pinball (`Input/IMC_pinball`):

| Acción | Tecla | Input Action |
|---|---|---|
| Flipper izquierdo | **Q** | `Blipper_Izquierda` |
| Flipper derecho | **E** | `Blipper_Derecha` |
| Lanzador | **Barra espaciadora** | `Lanzador` |
| Reiniciar bola | **R** | `Reinicio` |

## Qué se ha implementado (tutorial de la práctica)

- **Posesión del pinball** (`Pinball` → sección *posses*): `OnComponentBeginOverlap` del `TriggerPosses` comprueba con un `==` que el actor que entra es el `Player Pawn`; si es así, `Possess` sobre el propio pinball y se llama a `ChangeMappingContex` del `BP_FirstPersonPlayerController`.
- **Cambio de Input Mapping Context** (`BP_FirstPersonPlayerController` → evento `ChangeMappingContex`): `ClearAllMappings` y `AddMappingContext(IMC_pinball, prioridad 1)`.
- **Input Actions** `Blipper_Derecha`, `Blipper_Izquierda`, `Lanzador` y `Reinicio` (trigger *Hold* con tiempo muy bajo) añadidas en el apartado *Mappings* por defecto de `IMC_pinball`.
- **Flippers**: un *Timeline* por flipper (0,1 s, de 0 a ±50°) que alimenta un `SetRelativeRotation` del eje Z. *Started* → `Play`; *Canceled/Completed* → `Reverse`, así se pueden mantener levantados.
- **Bola** (`Modelos/Pinball/Bola`): esfera como raíz, *Simulate Physics*, masa 0,5 kg, *Inertia Conditioning* desactivado, *Sleep Family = Custom* con umbral 0 (no se duerme), **CCD** activado, *Simulation Generates Hit Events* activado y material físico `NewPhysicalMaterial` (fricción 0,005, restitución 0,75).
- **Lanzador**: al pulsar *Lanzador*, si la bola está dentro de la caja `lanzador` se le aplica un `AddImpulse` (cambio de velocidad) en la dirección de la flecha `Arrow`.
- **Reinicio**: al pulsar *Reinicio* la bola se teletransporta al punto `spawn`, se anula su velocidad lineal y angular y la puntuación vuelve a 0.
- **Física con substepping** (Project Settings → Physics) para que los flippers no atraviesen la bola.

## Lista de mejoras sobre lo básico

- **Marcador de puntos en la máquina**: componente `TextRender` (`Marcador`) en el respaldo que muestra `Puntos: N`, inicializado en `BeginPlay`.
- **Puntuación**: cada vez que un kicker expulsa la bola (`ExpulsarBola`) se suman **100 puntos** y se actualiza el marcador.
- **Reinicio completo**: además de recolocar la bola, se pone a cero su velocidad y la puntuación.

> Ideas pendientes para subir nota: sonidos al golpear, partículas o luces que cambien de color al puntuar, combos o multiplicadores.

## Repositorio

El `.gitignore` solo sincroniza lo necesario: `Content/`, `Config/` y `Practica2.uproject`. Las carpetas `DerivedDataCache/`, `Intermediate/` y `Saved/` se regeneran al abrir el proyecto y no se suben.
