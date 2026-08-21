# **Propuesta OverZone** 

![alt](https://github.com/FacuScardaoni/OverZoneScardaoni/blob/main/imagenes%20wiki/Logo%20et35.jpeg)
**Fecha: 01/07/26** 

**Integrantes del grupo de trabajo Nombre y apellido:** Facundo Scardaoni  
**Índice** 

**1\. Introducción** 

**1.1** Objetivo 

**1.2** Alcance 

**1.2.1** Alcance mínimo 

**1.2.2** Alcance deseable 

**1.3** Modalidad en red 

**1.4** Temas a investigar 

**2\. Descripción de la propuesta** 

**2.1** Concepto general del videojuego **2.2** Tácticas de trabajo 

**2.3** Gráficos o bocetos ilustrativos **2.4** Estilo gráfico y ambientación 

**2.5** Tecnologías y herramientas de desarrollo **2.6** Controles 

**2.7** Mecánicas principales 

**2.8** Personajes y elementos 

**3**. Aportes del proyecto 

**4\.** Conclusión 

5\. Aprobación  
**1\. Introducción** 

OverZone será un videojuego multijugador competitivo en dos dimensiones (2D) con perspectiva Top-Down, ambientado en un universo de ciencia ficción futurista donde distintas organizaciones luchan por el control de una poderosa fuente de energía conocida como Núcleo Over. Los jugadores participarán en enfrentamientos por equipos dentro de arenas cerradas, utilizando armas de proyectiles, habilidades especiales y estrategias de posicionamiento para derrotar a sus rivales y cumplir las condiciones de victoria de cada partida. 

El proyecto busca combinar mecánicas de acción rápida con una arquitectura de red cliente-servidor desarrollada íntegramente por el alumno, priorizando la sincronización en tiempo real entre múltiples jugadores. De esta manera, además de ofrecer una experiencia de juego competitiva, permitirá aplicar los conocimientos adquiridos durante la materia Programación sobre Redes mediante el desarrollo de una aplicación distribuida donde la comunicación entre clientes y servidor constituya el eje principal del sistema. 

La propuesta toma inspiración en videojuegos pertenecientes al género Top-Down Multiplayer Arena Shooter, especialmente en la dinámica de combate y cooperación observada en títulos como Brawl Stars, aunque todas las mecánicas, personajes, historia, recursos gráficos y arquitectura del software serán desarrollados específicamente para este proyecto, otorgándole una identidad propia. 

**1.1 Objetivo** 

El objetivo del presente trabajo consiste en desarrollar un videojuego multijugador competitivo en dos dimensiones (2D), perteneciente al género Top-Down Multiplayer Arena 

Shooter, en el cual entre dos y cuatro jugadores puedan enfrentarse en tiempo real dentro de una arena de combate organizada por equipos. 

El propósito principal del proyecto es aplicar los conocimientos adquiridos durante la materia Programación sobre Redes, desarrollando una aplicación distribuida basada en una arquitectura Cliente-Servidor, donde múltiples clientes puedan comunicarse simultáneamente con un servidor central mediante los protocolos TCP y UDP. 

El funcionamiento mínimo del videojuego estará orientado a partidas disputadas dentro de una red local (LAN), dejando como posible mejora futura la implementación de conexiones a través de Internet. 

El servidor será responsable de administrar el estado general de cada partida, validar las  
acciones enviadas por los jugadores y sincronizar la información con todos los clientes conectados, garantizando que cada participante observe el mismo estado del juego en tiempo real. 

El videojuego será desarrollado utilizando las siguientes herramientas: 

● Java SE 21 (LTS) 

● LibGDX 1.13.5 

● IntelliJ IDEA Community Edition 2025.x 

● Gradle 

● Git y GitHub 

La propuesta integra conceptos de programación orientada a objetos, concurrencia, comunicación mediante sockets, sincronización de entidades y desarrollo de videojuegos, constituyendo una aplicación distribuida completa donde el aspecto más importante será la implementación de la comunicación en red. 

**1.2 Alcance** 

Con el objetivo de establecer claramente los límites del proyecto y facilitar su planificación, se definen dos niveles de alcance. 

El primero corresponde al alcance mínimo, integrado por todas las funcionalidades indispensables para considerar el proyecto finalizado y funcional. El segundo corresponde al alcance deseable, compuesto por características adicionales destinadas a enriquecer la experiencia del usuario una vez completados los objetivos principales relacionados con la comunicación en red. 

**1.2.1 Alcance mínimo** 

Como versión mínima funcional, el proyecto deberá permitir la conexión simultánea de entre dos y cuatro jugadores dentro de una misma partida utilizando una arquitectura Cliente-Servidor funcionando en una red local LAN. 

El servidor administrará completamente la partida mientras que cada jugador utilizará una aplicación cliente independiente. 

La versión mínima incluirá: 

● Menú principal. 

● Creación de partidas. 

● Unión a partidas existentes. 

● Arquitectura Cliente-Servidor.  
● Comunicación utilizando TCP y UDP. 

● Sincronización en tiempo real entre todos los clientes. 

● Un único mapa completamente funcional. 

● Movimiento en ocho direcciones. 

● Vista superior (Top-Down). 

● Sistema de colisiones. 

● Obstáculos estáticos. 

● Sistema de disparos mediante proyectiles. 

● Dos personajes jugables con habilidades diferentes. 

● Barra de vida. 

● Eliminación de jugadores. 

● Sistema de reaparición. 

● Puntaje por equipo. 

● Temporizador de partida. 

● HUD. 

● Pantalla final de resultados. 

La condición de victoria del alcance mínimo será sencilla y concreta. 

Cada partida tendrá una duración determinada por un temporizador. Al finalizar el tiempo establecido, el equipo que haya obtenido la mayor cantidad de eliminaciones será declarado ganador. 

De esta manera se reduce la complejidad inicial del proyecto y se prioriza el correcto funcionamiento de la arquitectura de red. 

**1.2.2 Alcance deseable** 

Una vez implementado el alcance mínimo, podrán incorporarse funcionalidades adicionales orientadas a mejorar la experiencia de juego. 

Entre ellas se encuentran: 

● Cuatro personajes completamente jugables. 

● Nuevos mapas. 

● Diferentes facciones. 

● Obstáculos destructibles. 

● Power-Ups temporales. 

● Modos alternativos de juego. 

● Control de zonas. 

● Configuración personalizada de partidas.  
● Salas independientes. 

● Ranking interno. 

● Estadísticas detalladas. 

● Música (Se usarán recursos propios, libres de derechos o con licencia permitida). ● Efectos de sonido. 

● Animaciones más elaboradas. 

● Partidas a través de Internet. 

Todas estas funcionalidades estarán supeditadas al correcto funcionamiento de la arquitectura de red implementada en el alcance mínimo. 

**1.3 Modalidad en red** 

Uno de los aspectos más importantes del proyecto será el desarrollo de la comunicación entre los distintos jugadores utilizando una arquitectura Cliente-Servidor. 

El sistema estará compuesto por una aplicación Servidor y múltiples aplicaciones Cliente. 

Cada jugador ejecutará una instancia del cliente desde su computadora. El cliente será responsable de capturar las acciones del jugador (movimiento, disparos, utilización de habilidades y demás entradas del usuario) y enviarlas al servidor. 

El servidor constituirá la autoridad principal de la partida. Será responsable de mantener el estado completo del juego, administrar las entidades existentes, validar todas las acciones importantes y sincronizar permanentemente la información con cada uno de los clientes conectados. 

Esto permitirá garantizar que todos los jugadores visualicen el mismo estado de la partida en tiempo real, evitando inconsistencias entre las diferentes computadoras. 

**Servidor autoritativo** 

El servidor implementará un modelo de Servidor Autoritativo. 

Esto significa que ningún cliente podrá decidir por sí mismo eventos importantes de la partida. 

Por ejemplo, un cliente podrá informar que ha disparado un proyectil, pero será el servidor quien determinará: 

● Si el disparo impactó. 

● Qué jugador recibió daño. 

● Cuánta vida perdió. 

● Si el jugador fue eliminado. 

● Cuándo reaparecerá.  
● Qué equipo suma puntos. 

● Cuándo finaliza la partida. 

De esta forma se mantiene la consistencia del juego y se evita que cada cliente tenga una versión diferente de la partida. 

**Uso de TCP y UDP** 

Debido a que no toda la información posee el mismo nivel de criticidad, el proyecto utilizará ambos protocolos de transporte. 

**Información transmitida mediante UDP** 

El protocolo UDP será utilizado para información que requiere gran velocidad y puede tolerar la pérdida ocasional de algunos paquetes. 

Entre estos datos se encuentran: 

● Posición de los jugadores. 

● Dirección de movimiento. 

● Dirección de apuntado. 

● Posición de los proyectiles. 

● Trayectoria de disparos. 

● Estado de movimiento. 

● Actualizaciones frecuentes del escenario. 

Estas actualizaciones serán enviadas constantemente para lograr un movimiento fluido entre todos los clientes. 

**Información transmitida mediante TCP** 

El protocolo TCP será utilizado para aquellos eventos cuya pérdida podría provocar inconsistencias en el estado de la partida. 

Entre ellos se incluyen: 

● Conexión inicial. 

● Creación de partidas. 

● Unión a partidas. 

● Selección de personaje. 

● Inicio de partida. 

● Eliminaciones. 

● Reaparición de jugadores. 

● Actualización del puntaje. 

● Finalización de la partida. 

● Pantalla de resultados. 

El uso combinado de ambos protocolos permitirá aprovechar las ventajas de cada  
uno, obteniendo un sistema de comunicación eficiente y confiable. 

**1.4 Temas a investigar** 

Para el correcto desarrollo del proyecto será necesario investigar, comprender e implementar diferentes conceptos relacionados tanto con el desarrollo de videojuegos como con la programación distribuida y las comunicaciones en red. 

Debido a que el objetivo principal del proyecto consiste en desarrollar un videojuego multijugador utilizando una arquitectura Cliente-Servidor, una parte importante del trabajo estará orientada al estudio de tecnologías y técnicas de sincronización de información entre múltiples computadoras. 

Los principales temas a investigar serán los siguientes: 

● Arquitectura Cliente-Servidor. 

● Comunicación mediante sockets TCP en Java. 

● Comunicación mediante sockets UDP en Java. 

● Programación concurrente utilizando hilos. 

● Sincronización de entidades en tiempo real. 

● Replicación del estado del juego. 

● Servidor autoritativo. 

● Serialización y deserialización de paquetes de datos. 

● Manejo de latencia en videojuegos multijugador. 

● Interpolación y suavizado del movimiento de los jugadores. 

● Sincronización de proyectiles. 

● Sincronización de habilidades especiales. 

● Sincronización de reapariciones. 

● Validación de acciones desde el servidor. 

● Manejo de desconexiones inesperadas. 

● Pruebas utilizando múltiples clientes en una misma computadora. 

● Pruebas utilizando varias computadoras dentro de una red LAN. 

● Gestión de recursos gráficos mediante LibGDX. 

● Animación de sprites. 

● Diseño de mapas utilizando Tiled Map Editor. 

● Manejo de colisiones. 

● Detección de impactos. 

● Organización del proyecto utilizando Gradle. 

● Control de versiones mediante Git y GitHub. 

La investigación de estos temas permitirá desarrollar una aplicación distribuida robusta, donde la sincronización entre clientes y servidor constituya el aspecto técnico más importante del proyecto.  
**2\. Descripción de la propuesta** 

En esta sección se presenta una descripción general del funcionamiento del videojuego, su organización durante el desarrollo, el estilo visual previsto, las herramientas que serán utilizadas y las principales mecánicas que formarán parte de la versión final. 

Asimismo, se describen los personajes, elementos del escenario y demás características que permitirán comprender el funcionamiento general del sistema antes de comenzar su implementación. 

**2.1 Concepto general del videojuego** 

OverZone será un videojuego competitivo multijugador donde dos equipos deberán enfrentarse dentro de arenas cerradas utilizando armas de proyectiles, habilidades especiales y estrategias de posicionamiento para obtener la mayor cantidad de eliminaciones antes de que finalice el tiempo establecido. 

Cada partida comenzará con los jugadores ubicados en diferentes zonas de aparición distribuidas sobre el mapa. 

Durante el combate, los participantes deberán desplazarse por el escenario utilizando los obstáculos como cobertura mientras coordinan sus movimientos con el resto del equipo para obtener ventajas tácticas sobre sus oponentes. 

Cada personaje contará con un estilo de juego diferente, permitiendo que cada integrante del equipo cumpla un rol específico dentro del combate. 

Para la versión mínima del proyecto, el modo de juego consistirá en un **combate por equipos basado en eliminaciones**. 

Cada eliminación otorgará un punto al equipo correspondiente. 

Cuando un jugador sea derrotado, permanecerá algunos segundos fuera de combate antes de reaparecer automáticamente en una zona segura del mapa. 

La partida tendrá una duración determinada por un temporizador. 

Una vez agotado el tiempo, el servidor calculará automáticamente el puntaje obtenido por cada equipo y declarará como ganador al que haya conseguido la mayor cantidad de eliminaciones. 

En futuras versiones podrán incorporarse otros modos de juego, como control de zonas,  
captura de objetivos, supervivencia o modalidades cooperativas, aunque estos quedarán fuera del alcance mínimo del proyecto. 

**Historia** 

La historia del videojuego se sitúa hacia finales del siglo XXII. 

Durante una serie de exploraciones científicas realizadas sobre antiguos yacimientos minerales, la humanidad descubrió un nuevo material energético denominado **Núcleo Over**. 

Este recurso posee una capacidad energética extraordinaria, suficiente para alimentar ciudades enteras, impulsar tecnologías militares avanzadas y potenciar sistemas de inteligencia artificial de última generación. 

Su descubrimiento provocó el surgimiento de numerosas organizaciones que comenzaron una carrera por controlar los principales yacimientos del planeta. 

Ante el riesgo de una guerra global, las principales potencias decidieron establecer un sistema de resolución de conflictos basado en enfrentamientos organizados dentro de instalaciones especialmente construidas alrededor de cada Núcleo Over. 

Estas instalaciones reciben el nombre de **OverZones**. 

Cada OverZone funciona como una arena tecnológica donde distintas organizaciones envían a sus mejores combatientes para disputar el control del recurso mediante combates reglamentados. 

Cada victoria fortalece la influencia de la organización vencedora sobre los Núcleos Over, mientras que cada derrota representa la pérdida de importantes recursos energéticos. 

El jugador asumirá el papel de uno de estos combatientes, participando en el torneo y enfrentándose contra representantes de las distintas facciones existentes. 

**2.2 Tácticas de trabajo** 

El desarrollo del proyecto será realizado de forma individual. 

Para facilitar su organización, el trabajo será dividido en distintas etapas, permitiendo implementar progresivamente las funcionalidades del videojuego y validar el correcto funcionamiento de cada componente antes de continuar con el siguiente. 

La planificación propuesta será la siguiente. 

**Etapa 1 – Preparación del proyecto**  
Durante esta etapa se realizará la creación del proyecto utilizando LibGDX y Gradle. 

Además, se configurará la estructura inicial del repositorio GitHub, la organización de paquetes, el sistema de compilación y las dependencias necesarias para el desarrollo. 

También se desarrollarán las primeras pantallas del videojuego, incluyendo el menú principal y la navegación básica entre interfaces. 

**Etapa 2 – Prototipo local** 

En esta etapa se implementarán las mecánicas básicas sin utilizar comunicación en red. Se desarrollarán: 

● Movimiento Top-Down. 

● Cámara. 

● Colisiones. 

● Sistema de disparos. 

● Barra de vida. 

● HUD. 

● Mapa inicial. 

El objetivo será validar el funcionamiento general del videojuego antes de incorporar la arquitectura distribuida. 

**Etapa 3 – Desarrollo del servidor** 

Una vez obtenido un prototipo funcional, se comenzará el desarrollo de la aplicación servidor. 

Durante esta etapa se implementarán: 

● Creación del servidor. 

● Administración de clientes conectados. 

● Recepción de mensajes. 

● Envío de información. 

● Gestión de múltiples conexiones mediante hilos. 

Posteriormente se realizarán las primeras pruebas conectando dos clientes sobre una misma computadora.  
**Etapa 4 – Sincronización en red** 

En esta fase se desarrollará el núcleo principal del proyecto. 

Se implementará la sincronización en tiempo real entre todos los clientes conectados. Entre los elementos sincronizados se encontrarán: 

● Posición de jugadores. 

● Dirección de movimiento. 

● Rotación. 

● Disparos. 

● Proyectiles. 

● Barra de vida. 

● Eliminaciones. 

● Puntaje. 

También comenzarán las pruebas utilizando varias computadoras dentro de una red local. 

**Etapa 5 – Mecánicas de combate** 

Luego de completar la comunicación en red se incorporarán las mecánicas propias del videojuego. 

Entre ellas: 

● Validación de impactos. 

● Daño. 

● Eliminaciones. 

● Reaparición. 

● Habilidades especiales. 

● Sistema de puntaje. 

● Temporizador. 

Todas estas acciones serán administradas por el servidor  
autoritativo. **Etapa 6 – Contenido** 

Con la base técnica finalizada se incorporarán los contenidos del 

videojuego. En esta etapa se desarrollarán: 

● Personajes. 

● Animaciones. 

● Sprites. 

● Efectos visuales. 

● Escenario definitivo. 

● Música. 

● Efectos de sonido. 

**Etapa 7 – Pruebas y optimización** 

Finalmente se realizarán pruebas completas del sistema. 

Se verificará: 

● Estabilidad del servidor. 

● Sincronización entre clientes. 

● Consumo de recursos. 

● Corrección de errores. 

● Balance del juego. 

● Optimización del código. 

Las pruebas finales se realizarán utilizando entre dos y cuatro computadoras conectadas a una misma red local LAN. 

**Organización del trabajo** 

Debido a que el proyecto será desarrollado de manera individual, todas las tareas serán realizadas por el alumno responsable. 

Las actividades incluirán: 

● Diseño funcional. 

● Desarrollo del servidor.  
● Desarrollo del cliente. 

● Implementación de las mecánicas. 

● Diseño de mapas. 

● Elaboración de sprites. 

● Integración de recursos gráficos. 

● Pruebas de comunicación. 

● Documentación del proyecto. 

● Gestión del repositorio GitHub. 

Esta organización permitirá mantener un control claro sobre el avance del proyecto y facilitará la planificación de cada etapa de desarrollo. 

**2.3 Gráficos o bocetos ilustrativos** 

Con el objetivo de representar visualmente la propuesta del videojuego, durante el desarrollo se utilizarán distintos bocetos, referencias gráficas y recursos conceptuales que servirán como guía para el diseño artístico y la implementación de la interfaz. 

Las imágenes incluidas en esta propuesta tienen únicamente un propósito ilustrativo y no representan necesariamente los recursos gráficos finales del videojuego. 

**Referencia de arena Top-Down** 

![alt](https://github.com/FacuScardaoni/OverZoneScardaoni/blob/main/imagenes%20wiki/Referencia%20de%20arenta%20Top-Down.jpg) 

(Imagen tomada de uno de los mapas del juego Brawl Stars).  
**Descripción de la imagen** 

Referencia visual externa utilizada como inspiración para la distribución general de una arena competitiva con perspectiva Top-Down. 

La imagen permite observar la organización del escenario, la ubicación de obstáculos, las zonas de circulación y la lectura visual del mapa durante una partida. 

No será utilizada como recurso gráfico dentro del videojuego, sino únicamente como referencia para el diseño de escenarios propios. 

**Hoja conceptual de sprites** 

![alt](https://github.com/FacuScardaoni/OverZoneScardaoni/blob/main/imagenes%20wiki/Hoja%20conceptual%20de%20sprites.jpg)

(Boceto de sprites desarrollado con IA) 

**Descripción de la imagen** 

Boceto conceptual desarrollado con IA utilizado para definir el estilo gráfico de los personajes. 

La hoja de sprites representa las distintas direcciones de movimiento y servirá como base para las futuras animaciones de caminar, disparar, recibir daño y utilizar habilidades especiales. 

Los sprites podrán modificarse durante el desarrollo según las necesidades del proyecto.  
**Boceto del HUD** 

Como parte del diseño preliminar del videojuego se prevé una interfaz sencilla que permita visualizar toda la información importante durante la partida. 

El HUD estará compuesto por: 

● Barra de vida del jugador. 

● Tiempo restante. 

● Puntaje de ambos equipos. 

● Personaje seleccionado. 

● Indicador de recarga de habilidad especial. 

● Contador de eliminaciones. 

El diseño buscará ocupar la menor cantidad posible de espacio en pantalla para no interferir con la visibilidad del escenario. 

![alt](https://github.com/FacuScardaoni/OverZoneScardaoni/blob/main/imagenes%20wiki/BOCETO%20DEL%20HUD.jpg)

(Boceto de hud mapa y juego desarrollado con IA) 

**Boceto del mapa propio** 

Durante las primeras etapas del desarrollo se elaborará un mapa propio utilizando **Tiled Map Editor**, basado en una arena cerrada con distribución simétrica para garantizar un equilibrio entre ambos equipos. 

El escenario contará con: 

● Muros exteriores. 

● Obstáculos utilizados como cobertura. 

● Zonas de aparición. 

● Espacios abiertos para enfrentamientos.  
● Pasillos laterales. 

● Área central de mayor intensidad de combate. 

Inicialmente se desarrollará un único mapa completamente funcional, dejando la incorporación de nuevos escenarios como parte del alcance deseable. 

**2.4 Estilo gráfico y ambientación** 

OverZone utilizará una perspectiva Top-Down (vista superior), característica de los videojuegos de disparos en arena donde el jugador observa el escenario desde arriba y controla libremente el desplazamiento de su personaje. 

El apartado artístico estará basado en gráficos Pixel Art, buscando un estilo visual moderno, limpio y fácilmente identificable durante las partidas multijugador. La elección de este estilo responde principalmente a dos objetivos. 

En primer lugar, permite concentrar una mayor cantidad de tiempo en el desarrollo del sistema de comunicación en red, que constituye el aspecto técnico principal del proyecto. 

En segundo lugar, el Pixel Art facilita la creación de animaciones y recursos gráficos sin requerir herramientas de modelado tridimensional ni procesos de renderizado complejos. 

Todos los recursos gráficos serán desarrollados utilizando Aseprite o LibreSprite, mientras que los mapas serán diseñados mediante Tiled Map Editor, utilizando archivos compatibles con LibGDX. 

**Ambientación** 

La historia transcurre en un universo futurista donde la tecnología basada en los Núcleos Over ha transformado completamente la sociedad. 

Las arenas donde se desarrollan los combates estarán construidas alrededor de estas fuentes de energía y combinarán elementos tecnológicos con estructuras industriales abandonadas. 

Entre los escenarios previstos se encuentran: 

● Laboratorios de investigación. 

● Complejos industriales automatizados. 

● Bases militares. 

● Instalaciones científicas. 

● Centros de extracción del Núcleo Over.  
Cada escenario buscará modificar las estrategias de combate mediante diferentes distribuciones de obstáculos y zonas de cobertura. 

**Facciones** 

Cada organización contará con una identidad visual claramente diferenciada para facilitar la identificación de los personajes durante las partidas. 

Las facciones previstas serán: 

**CyberCore** 

Especializada en inteligencia artificial, robótica e implantes 

cibernéticos. Paleta predominante: 

● Azul. 

● Celeste. 

● Violeta. 

**Titan Force **

Organización militar dedicada al desarrollo de armamento pesado. 

Paleta predominante: 

● Gris metálico. 

● Rojo. 

● Negro. 

**Shadow Syndicate** 

Organización clandestina especializada en infiltración y espionaje. 

Paleta predominante: 

● Negro. 

● Rojo oscuro. 

● Detalles luminosos.  
**Aegis Protocol** 

Corporación dedicada al desarrollo de tecnología médica y sistemas defensivos. Paleta predominante: 

● Blanco. 

● Verde. 

● Cian. 

**2.5 Tecnologías y herramientas de desarrollo** 

Para el desarrollo del proyecto se utilizarán herramientas orientadas tanto a la programación como al diseño gráfico, la administración del código fuente y la documentación. 

Las principales tecnologías serán las siguientes: 

**Herramienta Utilización** 

Java SE 21 (LTS) Desarrollo completo del videojuego LibGDX 1.13.5 

Framework para videojuegos 2D IntelliJ IDEA Community Edition 

Entorno de desarrollo 

Gradle Administración del proyecto y 

dependencias 

Git Control de versiones 

GitHub Repositorio remoto 

Aseprite / LibreSprite Diseño Pixel Art 

Tiled Map Editor Diseño de mapas 

Audacity Edición de efectos de sonido 

Draw.io Diagramas y documentación 

La utilización conjunta de estas herramientas permitirá desarrollar un proyecto organizado, modular y fácilmente mantenible.  
Asimismo, el uso de Git y GitHub facilitará el seguimiento del avance del proyecto y permitirá mantener un historial completo de cambios durante todo el desarrollo. 

**2.6 Controles** 

El videojuego utilizará controles simples e intuitivos, similares a los presentes en otros títulos del mismo género. 

**Acción Control** 

Movimiento W A S D 

Apuntar Mouse 

Disparo básico Click izquierdo 

Habilidad especial Click derecho 

Pausa ESC 

Mouse   
Selección en 

menús 

Confirmar selección Click izquierdo 

Esta distribución permitirá controlar el personaje de manera fluida mientras se mantiene independencia entre el movimiento y la dirección de disparo. 

**2.7 Mecánicas principales** 

El jugador podrá desplazarse libremente en ocho direcciones utilizando el teclado, mientras apunta con el cursor del mouse y dispara proyectiles hacia cualquier dirección del escenario. 

Cada personaje contará con estadísticas propias que definirán su estilo de juego. Entre ellas se encuentran: 

● Vida máxima. 

● Velocidad de movimiento. 

● Daño del ataque básico. 

● Tiempo entre disparos.  
● Alcance. 

● Tiempo de recarga de la habilidad especial. 

Como referencia inicial, se propone utilizar los siguientes valores: 

**Parámetro Valor tentativo** 

Vida inicial 100 puntos 

Daño básico 20 puntos 

Tiempo de reaparición 5 segundos 

Duración de la partida 3 minutos 

Puntos por eliminación 1 punto 

10 segundos   
Tiempo de recarga de 

habilidad 

Estos valores podrán ajustarse durante las pruebas de balance del 

videojuego. **Sistema de combate** 

Cuando un proyectil impacte sobre un enemigo, el servidor verificará la colisión y descontará la cantidad de vida correspondiente. 

Si la vida del jugador llega a cero, el servidor registrará la eliminación, actualizará el puntaje del equipo contrario y comenzará el temporizador de reaparición. 

Durante ese tiempo el jugador permanecerá fuera del combate. 

Una vez finalizado el tiempo de espera, reaparecerá automáticamente en una zona segura del mapa. 

**Obstáculos** 

Los obstáculos tendrán dos funciones principales. 

En primer lugar impedirán el desplazamiento de los personajes. 

En segundo lugar bloquearán el paso de los proyectiles, permitiendo que los jugadores puedan utilizarlos como cobertura durante los enfrentamientos. 

**Habilidades especiales**  
Cada personaje dispondrá de una habilidad especial única. 

Las habilidades podrán utilizarse únicamente cuando finalice su tiempo de recarga. 

El servidor será responsable de validar su activación y sincronizar sus efectos con todos los clientes conectados. 

**Fuego amigo** 

En la versión mínima del proyecto **no existirá fuego amigo**. 

Los ataques realizados por un jugador solamente producirán daño sobre integrantes del equipo contrario. 

**Finalización de la partida** 

La partida finalizará cuando el temporizador llegue a cero. 

El servidor calculará automáticamente el puntaje obtenido por ambos equipos y anunciará el ganador. 

Posteriormente todos los clientes visualizarán una pantalla de resultados donde se mostrarán: 

● Equipo ganador. 

● Puntaje final. 

● Eliminaciones obtenidas. 

● Duración de la partida. 

Toda esta información será enviada mediante TCP para asegurar que todos los clientes reciban exactamente el mismo resultado. 

**2.8 Personajes y elementos** 

Uno de los aspectos principales de OverZone será la existencia de personajes con estilos de juego diferentes, permitiendo que cada jugador desempeñe un rol específico dentro del equipo. 

Cada personaje contará con estadísticas propias, un ataque básico y una habilidad especial que modificarán la forma de afrontar los enfrentamientos. 

Para la versión mínima del proyecto se implementarán dos personajes completamente funcionales. Los demás personajes formarán parte del alcance deseable y serán incorporados una vez finalizada la arquitectura de red y las mecánicas principales del videojuego.  
**Personajes del alcance mínimo** 

**Volt** 

**Facción** 

CyberCore 

**Rol** 

Asalto 

**Descripción** 

Volt es un combatiente especializado en ataques rápidos y desplazamientos ágiles. Gracias a su equipamiento cibernético puede recorrer grandes distancias en poco tiempo, convirtiéndose en uno de los personajes más difíciles de alcanzar. 

Su estilo de juego está orientado a sorprender al enemigo, atacar rápidamente y cambiar de posición antes de recibir daño. 

**Apariencia** 

Utiliza una armadura ligera de color azul con detalles luminosos de energía. Su casco incorpora un visor electrónico que le permite calcular trayectorias y detectar movimientos enemigos. 

**Estadísticas** 

● Vida: 100 

● Velocidad: Alta 

● Daño: Medio 

● Alcance: Medio 

● Cadencia de disparo: Alta 

**Ataque básico** 

Dispara ráfagas de proyectiles de energía que viajan rápidamente en línea recta. 

Cada proyectil produce daño moderado y desaparece al impactar contra un enemigo o un obstáculo.  
**Habilidad especial** 

**Impulso Over** 

Volt realiza una aceleración instantánea hacia la dirección seleccionada. 

Durante este desplazamiento aumenta considerablemente su velocidad, permitiéndole escapar de situaciones peligrosas o acercarse rápidamente a un enemigo. 

Tiempo de reutilización aproximado: 

10 segundos. 

**Brutus** 

**Facción** 

Titan Force 

**Rol** 

Tanque 

**Descripción** 

Brutus representa la fuerza bruta del equipo. 

Su pesada armadura le permite resistir grandes cantidades de daño mientras protege a sus compañeros durante los enfrentamientos. 

Es el personaje ideal para avanzar primero sobre posiciones enemigas y absorber ataques. **Apariencia** 

Posee una enorme armadura metálica reforzada con placas de titanio. 

Su arma principal consiste en un cañón de gran calibre adaptado para disparar proyectiles explosivos. 

**Estadísticas** 

● Vida: 180 

● Velocidad: Baja 

● Daño: Alto 

● Alcance: Medio  
● Cadencia de disparo: Baja 

**Ataque básico** 

Dispara proyectiles pesados que producen un daño considerable al impactar. 

Aunque su velocidad de disparo es reducida, cada impacto resulta muy peligroso para los enemigos. 

**Habilidad especial** 

**Escudo Cinético** 

Brutus activa un escudo frontal capaz de absorber parte del daño recibido durante algunos segundos. 

Mientras el escudo permanece activo reduce ligeramente su velocidad de movimiento. Tiempo de reutilización aproximado: 

15 segundos. 

**Personajes del alcance deseable** 

Los siguientes personajes se encuentran previstos para futuras versiones del proyecto. 

Su implementación dependerá de que el alcance mínimo haya sido completado satisfactoriamente.   
**Iris** 

**Facción** 

Aegis Protocol 

**Rol** 

Soporte 

**Descripción** 

Iris fue diseñada para asistir al resto del equipo mediante tecnología médica avanzada. 

Su principal función consiste en mantener con vida a sus compañeros y fortalecer la defensa del grupo durante los enfrentamientos.  
**Apariencia** 

Viste un traje blanco con detalles verdes y dispositivos holográficos utilizados para proyectar campos de energía. 

**Estadísticas** 

● Vida: 110 

● Velocidad: Media 

● Daño: Bajo 

● Alcance: Medio 

**Ataque básico** 

Dispara pequeños pulsos de energía capaces de causar un daño 

reducido. **Habilidad especial** 

**Campo de Regeneración** 

Genera una zona donde los aliados recuperan puntos de vida durante algunos segundos. 

El servidor será responsable de sincronizar el área de efecto y la recuperación de vida de todos los jugadores que permanezcan dentro de ella. 

Tiempo de reutilización aproximado: 

20 segundos. 

**Phantom** 

**Facción** 

Shadow Syndicate 

**Rol** 

Asesino 

**Descripción** 

Phantom basa su estrategia en la movilidad y el sigilo. 

Es extremadamente veloz y puede infiltrarse detrás de las líneas enemigas para eliminar rápidamente objetivos aislados. 

**Apariencia**  
Traje negro con detalles rojos y un casco completamente cerrado que dificulta identificar su rostro. 

**Estadísticas** 

● Vida: 90 

● Velocidad: Muy alta 

● Daño: Alto 

● Alcance: Corto 

**Ataque básico** 

Lanza proyectiles de alta velocidad con un elevado daño individual. 

**Habilidad especial** 

**Camuflaje Óptico** 

Durante algunos segundos reduce considerablemente su visibilidad, dificultando que los enemigos puedan localizarlo. 

El servidor será responsable de sincronizar correctamente el estado del personaje para garantizar que todos los clientes observen el mismo efecto visual. 

Tiempo de reutilización aproximado: 

18 segundos.   
**Elementos del escenario** 

Además de los personajes, el mapa estará compuesto por distintos elementos interactivos que influirán directamente sobre el desarrollo de la partida. 

**Obstáculos** 

Los obstáculos serán estructuras estáticas distribuidas estratégicamente dentro de la arena. Cumplirán dos funciones principales: 

● Bloquear el desplazamiento de los jugadores. 

● Detener los proyectiles utilizados durante el combate. 

Estos elementos obligarán a los jugadores a planificar mejor sus movimientos y aprovechar las zonas de cobertura.  
**Zonas de aparición** 

Cada equipo dispondrá de una zona segura donde los jugadores reaparecerán luego de ser eliminados. 

Estas posiciones estarán ubicadas en extremos opuestos del mapa para evitar enfrentamientos inmediatos al reaparecer. 

**Proyectiles** 

Los proyectiles constituirán el principal método de ataque del juego. 

Cada proyectil almacenará información como: 

● Posición. 

● Dirección. 

● Velocidad. 

● Daño. 

● Jugador que lo disparó. 

El servidor verificará continuamente su trayectoria y determinará cuándo impactan contra un enemigo o un obstáculo.   
**HUD** 

Durante toda la partida el jugador visualizará una interfaz con la información más importante. 

El HUD mostrará: 

● Barra de vida. 

● Puntaje de ambos equipos. 

● Tiempo restante. 

● Estado de la habilidad especial. 

● Personaje seleccionado. 

Toda esta información será actualizada automáticamente por el servidor para asegurar que todos los clientes mantengan el mismo estado de la partida. 

**Sincronización de entidades**  
Debido a que OverZone será un videojuego multijugador, el servidor deberá sincronizar permanentemente todas las entidades activas del escenario. 

Entre ellas: 

● Jugadores. 

● Proyectiles. 

● Vida. 

● Eliminaciones. 

● Reapariciones. 

● Puntaje. 

● Temporizador. 

● Activación de habilidades especiales. 

El objetivo es garantizar que todos los participantes observen exactamente el mismo estado del juego en tiempo real, evitando inconsistencias entre clientes. 

**3\. Aportes del proyecto** 

El desarrollo de **OverZone** representa una integración de los principales contenidos trabajados durante la formación en Programación, combinando conceptos de programación orientada a objetos, estructuras de datos, concurrencia, comunicación en red y desarrollo de videojuegos dentro de un único proyecto. 

A diferencia de un videojuego local tradicional, el principal desafío técnico consistirá en implementar un sistema distribuido capaz de mantener sincronizados múltiples clientes conectados simultáneamente a un servidor, garantizando que todos los jugadores compartan el mismo estado de la partida en tiempo real. 

El proyecto permitirá poner en práctica conocimientos relacionados con el desarrollo de aplicaciones cliente-servidor utilizando sockets TCP y UDP, administrando la comunicación entre procesos independientes y resolviendo problemas asociados a la sincronización de información, transmisión de datos y concurrencia. 

Uno de los aportes más importantes será el desarrollo de un servidor autoritativo, encargado de validar todas las acciones críticas del juego antes de sincronizarlas con los clientes. 

Esto permitirá que eventos como los impactos de los proyectiles, la pérdida de vida, las eliminaciones, las reapariciones, la actualización del puntaje y la finalización de la partida sean determinados únicamente por el servidor, evitando inconsistencias entre los distintos clientes y garantizando una mayor coherencia del estado global del juego. 

Asimismo, el proyecto aplicará el uso combinado de los protocolos TCP y UDP, aprovechando las ventajas específicas de cada uno según el tipo de información transmitida.  
Las actualizaciones frecuentes del estado del juego, como el movimiento de los jugadores y la posición de los proyectiles, serán enviadas mediante UDP para reducir la latencia y mejorar la fluidez de la experiencia. 

Por otro lado, los eventos cuya pérdida podría generar inconsistencias, como la conexión de jugadores, la creación de partidas, la selección de personajes, las eliminaciones, la actualización del puntaje y la finalización de la partida, serán transmitidos mediante TCP para garantizar su correcta recepción. 

Desde el punto de vista del desarrollo de software, OverZone también permitirá fortalecer habilidades relacionadas con: 

● Diseño de arquitecturas distribuidas. 

● Organización modular del código. 

● Aplicación de principios de Programación Orientada a Objetos. 

● Uso de hilos para atender múltiples clientes simultáneamente. 

● Gestión de recursos gráficos mediante LibGDX. 

● Diseño de mapas utilizando Tiled. 

● Elaboración de sprites Pixel Art. 

● Control de versiones mediante Git y GitHub. 

● Documentación técnica del proyecto. 

Además del componente técnico, el videojuego incorpora un universo propio basado en el conflicto por el Núcleo Over, aportando identidad al proyecto mediante una ambientación original, personajes con roles diferenciados y mecánicas que fomentan el trabajo en equipo y la planificación estratégica. 

En conjunto, el proyecto constituye una aplicación completa que combina desarrollo de videojuegos y programación sobre redes, representando una oportunidad para aplicar de manera práctica los conocimientos adquiridos durante la formación técnica. 

**4\. Conclusión** 

OverZone propone el desarrollo de un videojuego multijugador competitivo cuya principal característica es la implementación de una arquitectura cliente-servidor desarrollada íntegramente en Java, utilizando sockets TCP y UDP para sincronizar en tiempo real el estado del juego entre múltiples jugadores. 

El proyecto busca demostrar la aplicación práctica de los contenidos abordados durante la materia Programación sobre Redes, priorizando el diseño de un sistema distribuido robusto, escalable y correctamente organizado antes que la incorporación de una gran cantidad de contenido visual o mecánico. 

Para reducir riesgos y asegurar una entrega funcional, el alcance mínimo se centra en  
implementar un único modo de juego, un mapa completamente operativo y dos personajes jugables, dejando como mejoras futuras la incorporación de nuevos personajes, mapas, modos de juego y funcionalidades adicionales. 

La utilización de un servidor autoritativo permitirá mantener la coherencia del estado de la partida, validando los eventos críticos y sincronizando la información con todos los clientes conectados, aspecto fundamental en el desarrollo de aplicaciones multijugador. 

Finalmente, la combinación de herramientas como Java, LibGDX, Gradle, Git, GitHub y Tiled permitirá desarrollar un proyecto organizado y mantenible, integrando conocimientos de programación orientada a objetos, concurrencia, comunicación en red y desarrollo de videojuegos dentro de una propuesta original y técnicamente desafiante. 

**5\. Aprobación** 

**Tema del proyecto:** 

OverZone – Videojuego multijugador 2D Top-Down de disparos en arena. 

**Integrante** 

Facundo Scardaoni 

Firma: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ 

**Docente** 

Firma: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ 

Fecha: \_\_\_\_ / \_\_\_\_ / \_\_\_\_\_\_

