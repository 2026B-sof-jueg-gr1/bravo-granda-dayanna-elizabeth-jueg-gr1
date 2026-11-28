# La Travesía de la Pelotita: Narrativa Oficial (Misión 1: *El Alma del Juego*)

> Escrito para: estudiantes y colaboradores del taller, y lectores de la documentación del repositorio.

## 1. Logline

Una pelotita de goma sin nombre ha perdido el camino de vuelta a casa. Para reencontrarse con sus amigos, deberá cruzar ocho paisajes del mundo (de Ecuador, Brasil, Colombia, Estados Unidos y una Navidad nevada), superar calles, redondeles y obstáculos, y llegar a la *Casa del Reencuentro* antes de que la última luz del día se apague.

## 2. Lore y Sinopsis del Universo

### 2.1 Historia de fondo

Hace mucho tiempo, un grupo de esferas vivía en armonía en la *Casa del Reencuentro*, un lugar en lo alto de una colina donde cada tarde se reunían a contar historias. Una tormenta inesperada las dispersó por el mundo. Cada una cayó en un paisaje distinto, y las historias se fragmentaron.

La pelotita despierta en el Centro Histórico de Quito, rodeada de fachadas coloniales y adoquines pulidos por siglos de pasos. Sabe apenas dos cosas: que sus amigos la esperan, y que el camino de regreso está marcado por las señales que cada lugar conserva. Cada paisaje que completa le entrega una pista, y cada pista la acerca a la colina.

### 2.2 Paisajes de la travesía

El viaje sigue un orden de dificultad creciente. Cada paisaje se desbloquea al completar el anterior.

| # | Paisaje | Inspiración | Carácter | Desafío principal |
|---|---|---|---|---|
| 1 | **Quito Colonial** | Centro Histórico, cuestas y escalinatas | Atardecer cálido, piedra y teja | Cuestas de adoquín y un auto que cruza la calle |
| 2 | **Andes Verdes** | Páramo y valles andinos | Niebla y hierba húmeda | Suelo resbaladizo y ráfagas de viento |
| 3 | **Guayaquil Tropical** | Malecón 2000 y el Río Guayas | Calor, río y palmeras | Plataformas doradas que se mueven y avenidas con tráfico |
| 4 | **Costa de Manglar** | Esteros y manglares del litoral | Raíces, bruma y aguas tranquilas | Charcos que frenan el avance |
| 5 | **Río de Janeiro** | Corcovado y el Cristo Redentor | Montañas verdes y cielo luminoso | Escalones hacia la cima y un redondel giratorio |
| 6 | **Guatapé** | El Peñol y su embalse | Colinas verdes y aguas azules | Escalones de roca y un embalse que frena la pelota |
| 7 | **Nueva York** | Skyline de Manhattan y la Estatua de la Libertad | Bahía, muelle y ciudad | Tráfico en la avenida y un redondel en el puerto |
| 8 | **Navidad Nevada** | Pinos nevados y noche de invierno | Estrellas, nieve que cae y hielo | Suelo que resbala, autos y redondeles |

Al final del último paisaje, la pelotita llega a la *Casa del Reencuentro* y encuentra a sus amigos esperándola.

### 2.3 Sistema de personalización: el atuendo del viaje

La pelotita puede vestirse para el viaje. El jugador elige el atuendo antes de comenzar:

- **Chullo andino:** gorro de lana con franjas, para las alturas de Quito.
- **Bufanda:** abriga el cuello en las mañanas frías.
- **Ruana:** poncho de lana con franjas, para el viento del páramo.
- **Sombrero de paja toquilla:** fresco y elegante, para el sol de Guayaquil.
- **Impermeable:** capa amarilla para los esteros y la lluvia del manglar.

Los atuendos son accesorios visuales que expresan el origen de cada viajera. Se mantienen durante todo el viaje.

### 2.4 Avatares jugables

El jugador puede cambiar de avatar en cualquier momento del juego con la tecla **C**.

**La Pelota Clásica (alta movilidad).** Ligera, rápida y con rebote generoso. Salta más alto y responde de inmediato a cada impulso. Su debilidad es que se desvía con facilidad en pendientes y ante ráfagas de viento.

**La Esfera de Roca (peso pesado).** Lenta para arrancar y difícil de frenar. Se mece al moverse y se desliza más al detenerse, así que mantiene el impulso. Puede romper bloques frágiles cuando corre a toda velocidad. Su salto es más bajo y exige planificar cada trayectoria con antelación.

### 2.5 Reglas del viaje

- **Monedas:** cada paisaje tiene 35 monedas como objetivo. Para pasar al siguiente basta recoger la mitad (18).
- **Puntuación:** 100 puntos por cada moneda y 500 por completar un paisaje.
- **Desbloqueo:** los paisajes se completan en orden. Los que no se han desbloqueado no se pueden elegir en el menú.
- **Dificultad creciente:** en cada paisaje nuevo, los autos y las plataformas móviles se mueven más rápido.

## 3. Resonancia Ludonarrativa

La narrativa y la ingeniería de software comparten una misma idea: un sistema sólido se construye con piezas independientes que se componen entre sí.

- **Paisajes como módulos.** Cada paisaje es una unidad autónoma, con su propio diseño, reglas de física y contenido. Agregar un paisaje nuevo no exige reescribir el resto del proyecto. Esto refleja la modularidad: el cambio queda contenido y el sistema sigue funcionando.

- **Pesos como parámetros de configuración.** La pelota clásica y la esfera de roca comparten la misma lógica de física, con valores distintos de peso, aceleración, fricción y salto. En lugar de duplicar código, el juego define un comportamiento base y lo parametriza.

- **Atuendos como capas desacopladas.** El atuendo cambia la apariencia sin alterar la mecánica del personaje. La apariencia y el comportamiento viven en capas distintas, de modo que se pueden crear nuevos atuendos sin tocar el código de movimiento.

- **Progresión como estado.** El desbloqueo de paisajes y la puntuación son estado compartido del juego. Cada decisión del jugador actualiza ese estado, igual que un sistema que registra su progreso sin depender de la interfaz.

- **Escalabilidad narrativa.** Así como el código crece por incorporación de módulos, la historia crece por incorporación de paisajes y personajes. La *Casa del Reencuentro* funciona como punto de integración: todos los caminos convergen en un mismo destino.

En síntesis, la travesía de la pelotita es también una lección de arquitectura: cada paisaje, cada peso y cada atuendo son componentes independientes que, al unirse, forman un viaje completo.

## Aprendizaje

Cada paisaje enseña un lugar real a través de su mecánica, de modo que el jugador aprende mientras avanza. En los Andes Verdes, el viento del páramo desvía la trayectoria y la superficie resbala. Así se siente en el juego lo que describe el páramo, un ecosistema de alta montaña que capta agua de la neblina: el entorno condiciona cada movimiento. En la Costa de Manglar, los charcos frenan la pelotita, y ese freno recuerda al agua salobre donde crecen los manglares, bosques que dan refugio a peces y aves.

En Río de Janeiro, la subida por plataformas escalonadas evoca el camino hacia la cima del cerro Corcovado, donde se alza el Cristo Redentor. En Guatapé, el embalse frena a la pelota y las plataformas de roca piden subir paso a paso, en referencia al Peñol y su larga escalera de cientos de escalones. Quien sube esos escalones en el juego entiende que el ascenso exige paciencia y planificación, igual que en el lugar real.

Estas mecánicas conectan con la sección 3, *Resonancia Ludonarrativa*. Cada paisaje es un módulo cuya regla física expresa un rasgo del lugar, y el jugador experimenta esa regla antes de leerla. Al completar cada paisaje, una pregunta sobre el lugar refuerza lo vivido: el aprendizaje queda integrado en la travesía y no aparece como una lección aparte.
