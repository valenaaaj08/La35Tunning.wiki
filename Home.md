**Propuesta de tema**

**Laboratorio y Programación**

**6to año**

**Tema: La35Tunning**

<img width="150" height="150" alt="image2" src="https://github.com/user-attachments/assets/e49b8f4f-bc91-4086-9f47-81d7fe9a7066" />

**Fecha: 28/6/2026**

*Videojuego de Carreras de Aceleración (Drag Racing) Multijugador en red*

**Integrantes del grupo de trabajo:**  
**1\.** Valentin Von korff  
**2\.** Valentino Tropea  
**3\.** Mauro Zielinski

**Tabla de contenidos**

**1\. Introducción**

- 1.1 Objetivo  
- 1.2 Alcance  
  - 1.2.1 Alcance mínimo (MVP)  
  - 1.2.2 Alcance deseable  
- 1.3 Modalidad en red  
- 1.4 Temas a investigar

**2\. Descripción de la propuesta**

- 2.1 Flujo de una partida  
- 2.2 Controles  
- 2.3 Sistema de progresión y economía  
- 2.4 Garaje y tienda  
- 2.5 Gráficos o bocetos ilustrativos  
- 2.6 Tácticas de trabajo

**3\. Aportes**

**4\. Aprobación**

**1\. Introducción**

La35Tunning es un videojuego de carreras de aceleración (drag racing) en 2D, ambientado en competencias urbanas ficticias inspiradas en la cultura automovilística argentina. El juego recrea la emoción de las carreras de aceleración en escenarios ficticios basados en calles y ambientes reconocibles del país, manteniendo una identidad local propia dentro del universo del videojuego.

<img width="1478" height="676" alt="image4" src="https://github.com/user-attachments/assets/e0ea551e-64ee-4c03-b1ac-7cbf42cd6a00" />

Estilo visual generado completamente con IA del entorno de carrera propuesto. 

El proyecto propone una experiencia orientada al multijugador en red  y competitiva: dos jugadores se enfrentan en una picada de 400 metros, donde la habilidad al semáforo y la estrategia en el armado del auto son determinantes para ganar. El vehículo de cada jugador se mejora progresivamente mediante piezas compradas con el dinero obtenido en las carreras.

La inspiración visual y de jugabilidad es el género drag racing arcade, similar a juegos como Drag Racing Streets, pero con una identidad propia centrada en autos clásicos populares argentinos (Fiat Uno, VW Gol G3, Chevrolet Corsa) y escenarios reconocibles localmente.

**1.1 Objetivo**

Desarrollar un videojuego de carreras de aceleración (drag racing) en 2D, con vista lateral y perspectiva de cámara fija, que permita el enfrentamiento multijugador online entre dos jugadores en tiempo real. El juego será desarrollado en C\# utilizando el framework MonoGame 3.8.* sobre la plataforma .NET 8\. El juego utilizará una arquitectura cliente-servidor para coordinar y validar carreras entre dos jugadores en red local. Como alcance deseable, se incorporará persistencia de datos mediante perfiles de usuario, saldos, autos y piezas almacenados en una base de datos. 

El objetivo integra los siguientes aspectos técnicos y de diseño:

- **Competitividad online en tiempo real:** los jugadores se enfrentan en partidas reales donde el resultado depende exclusivamente de su habilidad.  
- **Sistema de progresión motivador:** el jugador reinvierte sus ganancias en mejoras para el auto, lo que genera una curva de progresión continua y motiva a seguir jugando.  
- **IA Fantasma como respaldo al matchmaking:** cuando no hay oponente disponible, el servidor despliega una IA con nombre aleatorio y tiempos realistas basados en registros de jugadores, incluyendo variación de reacción humana.

Además, el proyecto tiene como propósito académico aplicar e integrar los conocimientos adquiridos durante la cursada de Programación Orientada a Objetos y Programación sobre Redes, poniendo en práctica conceptos de arquitectura cliente-servidor, sincronización en red y desarrollo de software orientado a objetos.

**1.2 Alcance**

**1.2.1 Alcance Mínimo (MVP)**

El alcance mínimo representa las funcionalidades que el equipo se compromete a entregar de forma completa y funcional:

**Jugabilidad:**

- Carrera de 400 metros (Av. Lope de Vega) en vista lateral 2D.  
- Sistema de semáforo: el jugador debe presionar W en el momento justo para salir rápido. Una salida anticipada (antes del verde) implica una penalización o descalificación.  
- Control básico: la tecla W acelera el vehículo. La caja de cambios es automática, sin intervención del jugador.  
- La carrera finaliza cuando uno de los dos vehículos cruza la línea de meta. Gana quien llega primero. Si ambos salen al mismo tiempo y tienen autos similares, gana el de mejor tiempo de reacción.

**Autos y garaje:**

- El jugador comienza la partida con un vehículo inicial y puede comprar o desbloquear los otros dos durante su progreso en el juego.    
- Cada auto tiene estadísticas propias (aceleración, velocidad máxima, agarre).  
- Sistema de mejoras: el jugador puede comprar piezas de motor, neumáticos y turbo para mejorar el rendimiento de su vehículo.

<img width="1255" height="796" alt="image3" src="https://github.com/user-attachments/assets/b4ad1006-9fca-462d-8b31-eecf65113389" />

Estilo visual generado completamente con IA del entorno del garaje, donde el jugador puede realizar mejoras a sus vehículos.

**Sistema de economía y progresión:**

- El jugador gana dinero virtual al ganar carreras.  
- El dinero se usa en la tienda del garaje para comprar mejoras de piezas.  
- Las mejoras impactan directamente en las estadísticas del auto y mejoran el rendimiento en carrera.


**Multijugador en red:**

- Partidas 1 vs 1 entre jugadores conectados en una misma red local (LAN).

**Perfil e interfaz:**

- Menú principal, pantalla de garaje/tienda, pantalla de carrera y pantalla de resultados.

**Apartado técnico y de red:**

- Arquitectura cliente-servidor: MonoGame gestiona la interfaz y la física local; el servidor valida las carreras y administra la base de datos.  
- El servidor coordinará y validará la carrera entre ambos jugadores conectados.  
- El objetivo inicial será lograr una carrera cliente-servidor funcional en red local.  
- Datos temporales en memoria o archivos simples 

**1.2.2 Alcance Deseable**

Las siguientes funcionalidades se implementarán si el equipo cumple el MVP con anticipación:

- **Caja de cambios manual:** el jugador deberá soltar el acelerador y presionar el embrague en el momento exacto para cambiar de marcha. Esta mecánica agrega precisión y habilidad al control del vehículo.  
- **Multijugador por internet**: partidas 1 vs 1 entre jugadores conectados mediante Internet, utilizando un servidor.   
- **Persistencia de datos segura:** los perfiles, saldos y piezas de cada jugador se almacenan en una base de datos externa, eliminando cualquier posibilidad de manipulación local.  
- **Perfil e interfaz:** sistema de registro y login de usuario. Perfil del jugador con nombre, saldo, auto actual y estadísticas (victorias, derrotas, mejor tiempo).  
- **Sistema de apuestas:** antes de iniciar la carrera, el jugador puede apostar una cantidad de dinero virtual. El ganador obtiene ambas apuestas.  
- **Ranking global (Leaderboard):** tabla de posiciones basada en tiempos de carrera y nivel de mejora del vehículo.  
- **Sistema de retención:** sistema de recompensas diarias: ruleta o premio diario que otorgue dinero virtual o bonificaciones al jugador.  
- **Sistema de matchmaking:** básico para emparejar a jugadores disponibles.  
- **IA Fantasma**: si no hay oponente disponible, el servidor genera un rival con nombre aleatorio, con variación de reacción para simular comportamiento humano.  
- **Audio dinámico:** motor de sonido reactivo que ajusta el tono (pitch) del motor según las RPM en tiempo real durante la carrera.

**1.3 Modalidad en Red**

La35Tunning está diseñado principalmente para ofrecer una experiencia multijugador basada en una arquitectura cliente-servidor. El objetivo inicial del proyecto será lograr carreras funcionales entre dos jugadores conectados en una misma red local (LAN). Como mejora futura, se evaluará la posibilidad de extender el funcionamiento a través de Internet.

El flujo de una partida multijugador es el siguiente:

- El jugador inicia sesión con su usuario y contraseña desde el cliente (MonoGame).  
- Desde el menú principal accede a la pantalla de garaje para ver su auto actual, sus piezas instaladas y su saldo.  
- Cuando decide competir, presiona el botón de buscar partida. El servidor lo ingresa a la cola de matchmaking.  
- Si hay otro jugador disponible en cola, el servidor empareja a ambos y crea la sala de carrera.  
- Como alcance deseable, el sistema podrá asignar automáticamente una IA Fantasma cuando no se encuentren oponentes disponibles tras un tiempo de espera determinado.   
- Ambos jugadores (o el jugador y la IA en caso de llegar al alcance deseable) son ubicados en la pantalla de carrera con el semáforo de largada.  
- La carrera se desarrolla en tiempo real: ambos ven el recorrido de 400 metros y la posición del rival en pantalla.  
- El servidor valida el resultado de la carrera al finalizar: verifica los tiempos, detecta salidas anticipadas y determina al ganador.  
- El ganador recibe dinero virtual acreditado en su perfil. El perdedor no recibe recompensa (salvo bonificación por participación si se implementa en alcance deseable).  
- Si un jugador se desconecta durante la carrera, el servidor lo marca como abandono y otorga la victoria al oponente que permaneció conectado.


  **Elementos sincronizados durante la carrera:**

- Ambos jugadores visualizarán el mismo semáforo de largada.  
- Los dos vehículos comenzarán la carrera simultáneamente.  
- Cada jugador podrá observar la posición del rival en tiempo real.  
- El avance de ambos vehículos se actualizará continuamente durante la  carrera.  
- El servidor validará la llegada a la meta y determinará el ganador.  
- Ambos clientes recibirán el mismo resultado final de la carrera.  
- Si un jugador se desconecta, el servidor registrará el abandono y notificará 	el resultado correspondiente al otro jugador.

Dado que el juego es 1 vs 1, no existe cooperación ni compartición de recursos. Cada jugador compite de forma individual con su propio auto y sus propias mejoras.

**1.4 Temas a Investigar**

Para llevar adelante el proyecto, el equipo deberá investigar y aprender los siguientes temas:

**Alcance mínimo:**

**Desarrollo del juego con MonoGame:**

- Estructura de un proyecto en C\# con MonoGame.  
- Renderizado 2D: sprites, animaciones, cámara fija y vista lateral.  
- Física básica de aceleración para simular el comportamiento de un auto en una picada.  
- Gestión del ciclo de juego: Game Loop, estados de pantalla y transiciones.

**Mecánicas de juego:**

- Sistema de semáforo con medición de tiempo de reacción.  
- Simulación de caja de cambios automática.  
- Sistema de estadísticas de autos y cómo impactan las mejoras en el rendimiento.

**Arquitectura de red y servidor:**

- Comunicación cliente-servidor en tiempo real (TCP/UDP o WebSockets).  
- Sincronización de dos clientes en una misma carrera.  
- Manejo de desconexiones y reconexiones durante una partida.  
- Implementación y ejecución de un servidor dedicado para coordinar las carreras.  
- Pruebas de conexión entre dos clientes conectados a un mismo servidor en red local.  
- Metodologías de prueba para validar la sincronización de partidas en LAN.

**Base de datos:**

- Diseño de la base de datos: tablas de usuarios, autos, piezas, partidas y resultados.  
- Conexión y consultas desde el servidor hacia la base de datos.  
- Investigación y evaluación del motor de base de datos a utilizar (SQLite, MySQL o SQL Server).

**Organización y gestión del proyecto:**

- Control de versiones con Git y GitHub (ramas, pull requests, merge).  
- Gestión de tareas con Trello o GitHub Projects (tablero Kanban).  
- División de responsabilidades entre los tres integrantes del equipo.

**Alcance deseable:**

**Sistema de matchmaking e IA fantasma:** 

- Implementación de una cola de matchmaking simple.  
- Generación de tiempos de carrera realistas para la IA basados en registros reales.   
- Variación aleatoria del tiempo de reacción de la IA para simular comportamiento humano.


**Mecánicas de juego:**

- Simulación de caja de cambios manual.


**Arquitectura de red y servidor:**

- Validación del resultado de la carrera en el servidor (anti-cheating).

**Base de datos:**

- Seguridad básica: contraseñas hasheadas, protección contra inyección SQL.||

**2\. Descripción de la Propuesta**

La35Tunning es un juego de drag racing en 2D con vista lateral. El jugador ve su auto en el lado izquierdo de la pantalla y la pista de 400 metros se extiende hacia la derecha. La cámara es fija y el auto avanza hacia la meta durante los aproximadamente 10 a 15 segundos que dura cada carrera.

La pantalla de carrera muestra:

- El auto del jugador y el del oponente (o la IA), ubicados en carriles paralelos.  
- El semáforo de largada en el centro superior de la pantalla.  
- Una barra de velocidad o RPM en la interfaz.  
- El tiempo de carrera transcurrido.  
- La distancia restante hasta la meta.  
- Si el jugador pierde la carrera, no recibirá la recompensa principal, aunque podrá obtener una bonificación mínima por participación si esta funcionalidad se implementa.  
- Las mejoras adquiridas para los vehículos son permanentes y permanecen asociadas al perfil del jugador.

**2.1 Flujo de una Partida**

Una partida típica sigue este recorrido:

- En el alcance mínimo, el jugador ingresa un nombre o utiliza un perfil temporal para iniciar la prueba de carrera. En el alcance deseable, se incorporará login con usuario y contraseña.  
- Visita el garaje para revisar su auto, instalar mejoras compradas o comprar nuevas piezas con el dinero acumulado.  
- Cuando está listo, el jugador inicia una carrera y se conecta con otro jugador disponible dentro de la red local.  
- La pantalla de carrera carga y muestra el semáforo. Ambos competidores esperan la señal de largada.  
- El semáforo pasa por las luces rojas y se apaga: en ese momento el jugador debe presionar W para salir. Quien reaccione más rápido tiene ventaja en el arranque.  
- Si el jugador presiona W antes de que el semáforo se apague, comete salida anticipada y recibe penalización.  
- El auto acelera automáticamente mientras se mantiene presionada la tecla W. La caja de cambios cambia sola en el alcance mínimo.  
- La carrera dura entre 10 y 15 segundos. El primero en cruzar los 400 metros gana.  
- La pantalla de resultados muestra los tiempos de ambos, el ganador y el dinero virtual ganado.

**2.2 Controles**

Controles del alcance mínimo:

- **W:** acelerar durante la carrera.  
- **Enter / Click:** confirmar selecciones en menús.  
- **Escape:** pausar o volver al menú anterior.  
- **Mouse:** navegar por el garaje, la tienda y los menús.

Controles del alcance deseable (caja manual):

- **W:** controlar el acelerador.  
- **Shift izquierdo:** embrague.  
- **Soltar W \+ Shift \+ volver a W:** cambio de marcha en el momento exacto.

**2.3 Sistema de Progresión y Economía**

La progresión del jugador está basada en ganar dinero virtual y reinvertirlo en su auto:

- Al ganar una carrera el jugador recibe una recompensa en dinero virtual.  
- Ese dinero se usa en la tienda del garaje para comprar mejoras de tres categorías: motor, neumáticos y turbo.  
- Cada mejora tiene distintos niveles y precios. A mayor nivel, mayor impacto en el rendimiento del auto.  
- Las mejoras de motor afectan la aceleración. Los neumáticos mejoran el agarre en la largada. El turbo aumenta la velocidad máxima.  
- El jugador con mejor auto tiene ventaja en carrera, pero el tiempo de reacción al semáforo puede marcar la diferencia incluso con autos similares.

**2.4 Garaje y Tienda**

Desde el garaje el jugador puede:

- Ver las estadísticas actuales de su auto (aceleración, velocidad máxima, agarre).  
- Ver las piezas instaladas y su nivel actual.  
- Ir a la tienda para comprar mejoras disponibles con el dinero que tiene acumulado.  
- El jugador podrá seleccionar cuál de sus vehículos utilizar antes de cada carrera.  
- Todos los vehículos y mejoras podrán adquirirse utilizando dinero virtual obtenido dentro del juego.  
- El jugador dispondrá de un vehículo inicial predefinido, pudiendo desbloquear o adquirir nuevos autos a medida que progresa.

**2.5 Gráficos o Bocetos Ilustrativos**

A continuación se presentan los principales bocetos y referencias visuales utilizados para el diseño del videojuego. Estas imágenes tienen como objetivo representar la interfaz, la estética y las distintas pantallas que formarán parte del proyecto. Algunas imágenes corresponden a referencias visuales tomadas de otros videojuegos o a mockups provisorios utilizados como inspiración para el desarrollo.

- **Menú principal:** pantalla con logo del juego, botones de Jugar, Garaje y Salir.  
- **Pantalla de carrera:** vista lateral de la pista de 400 metros. Dos carriles paralelos con los autos. Semáforo en la parte superior. Barras de RPM/velocidad en los costados. Contador de tiempo.  
- **Garaje:** vista del auto seleccionado con sus estadísticas y piezas instaladas. Botones para acceder a la tienda.  
- **Tienda:** lista de mejoras disponibles con precio y descripción del impacto en las estadísticas.  
- **Pantalla de resultados:** tiempos de ambos competidores, ganador destacado, dinero ganado y botón para volver a buscar carrera.

<img width="1232" height="811" alt="image1" src="https://github.com/user-attachments/assets/cb110679-440b-4078-9ac9-9b4ca14fff1b" />

Estilo visual generado completamente con IA: recreando escenarios urbanos nocturnos de Buenos Aires y vehículos clásicos argentinos. 

Referencia visual externa: Drag Racing Streets. (ver:[https://www.youtube.com/watch?v=LLhE409KkVE](https://www.youtube.com/watch?v=LLhE409KkVE)).  
Inspiración para la vista lateral, el ritmo de carrera y la interfaz de drag racing

**2.6 Tácticas de Trabajo**

El equipo adoptará un enfoque de desarrollo incremental, priorizando el MVP antes de avanzar hacia el alcance deseable. Las etapas de desarrollo planificadas son:

- **Etapa 1 – Arquitectura y estructura base:** diseño de la arquitectura cliente-servidor, configuración del proyecto en C\# con MonoGame, creación del repositorio en GitHub y estructuración del proyecto.  
- **Etapa 2 – Prototipo local de carrera:** implementación del semáforo, física básica del vehículo, sistema de aceleración y visualización de la carrera de forma local.  
- **Etapa 3 – Servidor básico y comunicación en red:** desarrollo del servidor inicial y establecimiento de la comunicación entre dos clientes en una misma red local.  
- **Etapa 4 – Carrera multijugador sincronizada:** sincronización de la carrera entre ambos clientes, visualización del rival en tiempo real y determinación del ganador.  
- **Etapa 5 – Pantallas e interfaz:** menú principal, pantalla de garaje, pantalla de carrera y pantalla de resultados.  
- **Etapa 6 – Sistema de economía y mejoras:** recompensas por victoria, compra de mejoras y modificación de estadísticas del vehículo.  
- **Etapa 7 – Base de datos y perfiles (alcance deseable):** implementación de login, registro y persistencia de datos.  
- **Etapa 8 – Pulido y pruebas:** corrección de errores, optimización y pruebas multijugador.  
- **Etapa 9 (deseable) – Funcionalidades adicionales:** matchmaking, IA Fantasma, caja manual, apuestas, leaderboard y audio dinámico.

Herramientas y organización del equipo:

- **Control de versiones:** Git con repositorio en GitHub. Se usarán ramas separadas por funcionalidad y pull requests para integrar cambios.  
- **Gestión de tareas:** tablero Kanban en GitHub Projects o Trello para dividir y hacer seguimiento de tareas entre los tres integrantes.  
- **División de roles:**   
  - **Valentino Tropea:** arquitectura del proyecto, lógica de carrera, sistema de economía y pruebas.  
  - **Valentín Von Korff:** cliente en MonoGame, pantallas e interfaz, integración visual.  
  - **Mauro Zielinski:** servidor, comunicación en red, base de datos y funcionalidades adicionales.  
- **Pruebas multijugador:** las pruebas de red se realizarán entre los propios integrantes del grupo, conectados desde distintas máquinas.  
- **Pruebas planificadas:** se realizarán pruebas con dos clientes ejecutándose en la misma computadora, pruebas entre dos computadoras conectadas en red local, pruebas de desconexión durante la carrera, validación de llegada a meta y verificación del correcto envío y recepción de resultados entre cliente y servidor.

**3\. Aportes**

La35Tunning se diferencia de otros juegos del género por los siguientes aspectos:

- **Identidad cultural argentina:** el juego está centrado en la escena de competencias de aceleración urbanas ficticias inspiradas en Buenos Aires, con autos icónicos del automovilismo popular argentino (Fiat Uno, Gol G3, Corsa) y una pista basada en la Av. Lope de Vega. Esta identidad local lo distingue de cualquier otro juego de drag racing disponible.  
- **Competitividad online exclusiva:**  el proyecto busca ofrecer carreras 1 vs 1 mediante arquitectura cliente-servidor, comenzando por red local LAN y dejando el funcionamiento por Internet como alcance deseable.   
- **Sistema de progresión basado en decisiones:** el jugador no solo necesita reaccionar rápido al semáforo; también debe administrar su dinero y decidir qué piezas priorizar para mejorar su auto. Esta capa de estrategia agrega profundidad sin complicar la jugabilidad.  
- **IA Fantasma anti-frustración (aporte deseable):** cuando no hay oponentes reales disponibles, el servidor genera un rival virtual con comportamiento humano realista (variación de tiempo de reacción, tiempos basados en jugadores reales). Esto evita tiempos de espera largos y mantiene la experiencia competitiva.  
- **Arquitectura de validación en servidor:** toda la validación de resultados ocurre en el servidor. El cliente no puede modificar directamente sus tiempos ni el resultado final de la carrera, garantizando así la integridad de la competencia.  
- **Caja manual como diferencial de habilidad (aporte deseable):** la implementación de embrague y cambios manuales agrega una capa de dificultad que premia a los jugadores más experimentados, generando una curva de aprendizaje y razones para seguir mejorando más allá de las piezas del auto.

**4\. Aprobación**

Esta sección deja constancia de la aceptación del tema propuesto por parte del docente a cargo.

Firma: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Aclaración: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Fecha: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_