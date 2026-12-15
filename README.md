# Symbols EG HMI

**Prototipo en construcción para Node-RED y FlowFuse Dashboard 2.0.**

La idea es armar una HMI industrial desde un lienzo vacío, sin tener que dibujar un circuito nuevo para cada combinación. Colocas los equipos, conectas sus puertos y ves la misma escena en **2D y 3D**.

## Qué se está probando

- **Piezas iniciales:** tanque, válvulas y conjunto bomba–motor.
- **Conexiones visuales:** tuberías entre puertos de fluido y eje entre bomba y motor.
- **Datos simulados:** nivel del tanque, apertura de válvulas y estado de la bomba. La demo permite distinguir pérdida de señal de una parada normal.
- **Escenas editables:** añadir y mover piezas sin depender de un montaje fijo.

![Demostración del mismo circuito en 2D y 3D](demo-dashboard-2d-3d.png)

*Demostración temprana en Dashboard 2.0 con datos simulados.*

## Qué sigue

1. Hacer más visibles los conectores y resaltar qué puertos se pueden unir.
2. Mejorar el escalado en pantallas pequeñas y el giro con arrastre en 3D.
3. Revisar esta primera colección antes de sumar más equipos.

![Evolución del diseño 3D](evolucion-circuito-3d.png)

Este repositorio es solo una muestra del avance. **No contiene código fuente, flujos instalables, credenciales ni datos de operación reales.** El prototipo no está planteado para controlar equipos en producción.
