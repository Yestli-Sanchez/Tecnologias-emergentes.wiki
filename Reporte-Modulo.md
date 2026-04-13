# Introducción

En el contexto actual de la automatización industrial y la **Industria 4.0**, los sistemas robóticos han evolucionado hacia soluciones más flexibles, adaptables e inteligentes. Entre estas tecnologías destacan los **robots reconfigurables** y los **robots colaborativos (cobots)**, los cuales representan un cambio significativo respecto a los sistemas industriales tradicionales rígidos.

## Robots Reconfigurables

Los **robots reconfigurables** se caracterizan por su capacidad de modificar su estructura física, configuración o herramientas de trabajo para adaptarse a diferentes tareas y entornos. Este tipo de robots amplía considerablemente los alcances de la automatización, permitiendo que un mismo sistema pueda desempeñar múltiples funciones sin necesidad de rediseños completos.

Actualmente, se emplean en:

- Manufactura flexible  
- Industria automotriz  
- Logística  
- Investigación  

En términos económicos, su costo puede variar ampliamente dependiendo de su complejidad, desde algunos miles de dólares en prototipos académicos hasta más de **200,000 USD** en sistemas industriales avanzados.

## Robots Colaborativos

Los **robots colaborativos** están diseñados para trabajar de manera segura junto a operadores humanos, sin la necesidad de barreras físicas de protección.

En la industria de la manufactura y el ensamblaje, permiten:

- Integración directa humano-robot  
- Ensamblaje de precisión  
- Manipulación de materiales  
- Inspección y atornillado  

Su implementación facilita la producción flexible, especialmente en lotes pequeños y personalizados, al mismo tiempo que reduce errores y mejora la eficiencia operativa.

## Ejemplos y Alcances Actuales

Actualmente existen diversos tipos de robots colaborativos, principalmente en forma de brazos robóticos ligeros y sistemas de doble brazo.

Algunos ejemplos representativos incluyen:

- Universal Robots UR5e  
- ABB YuMi IRB 14000  
- KUKA LBR iiwa  
- FANUC CRX  

Estos robots pueden equiparse con distintas herramientas como:

- Pinzas (grippers)  
- Sistemas de visión artificial  
- Sensores de fuerza/torque  
- Herramientas de atornillado o soldadura  

Además, cuentan con modos de operación intuitivos como:

- Programación por enseñanza directa  
- Interfaces gráficas  
- Control basado en sensores  

En cuanto a costos, los robots colaborativos industriales suelen encontrarse en un rango aproximado de **25,000 a 70,000 USD**, dependiendo de sus capacidades y configuración.

# Diseño de Experimento

El presente experimento tiene como objetivo describir la forma en que se establece la comunicación y el control del robot Lite 6 para la generación de imágenes sobre papel, tomando como referencia el ejemplo disponible en el repositorio proporcionado.

## Comunicación con el robot Lite 6

El control del robot Lite 6 se realiza mediante una interfaz de programación basada en Python, en la cual se establece una conexión directa con el manipulador a través de su dirección IP. Este tipo de comunicación permite enviar comandos de movimiento, posicionamiento y control del efector final de manera remota.

De acuerdo con el ejemplo analizado, el flujo general de comunicación consiste en:

1. Inicialización de la conexión con el robot  
2. Configuración de parámetros de movimiento (velocidad, aceleración)  
3. Envío de comandos de trayectoria  
4. Ejecución de movimientos punto a punto  

Este esquema permite un control preciso del robot, necesario para tareas como el trazado de figuras o generación de imágenes.

## Control del robot para generación de imágenes

El control del Lite 6 se basa en la definición de trayectorias que el robot sigue para reproducir patrones sobre una superficie (papel). Estas trayectorias son generadas a partir de coordenadas previamente definidas.

En el ejemplo del repositorio, se observa que:

- Se utilizan movimientos lineales y articulares  
- El robot sigue secuencias de puntos (x, y, z)  
- Se controla el contacto con el papel mediante la coordenada Z  
- Se pueden generar figuras mediante la interpolación de trayectorias  

Este enfoque permite transformar información digital (coordenadas) en trazos físicos.

Herramienta empleada

Para la generación de imágenes, el robot utiliza un efector final sencillo, como un marcador o pluma, el cual permite realizar trazos sobre papel.

El control del efector final se basa en:

- Subir/bajar el marcador (control en eje Z)  
- Mantener presión constante sobre la superficie  
- Seguir trayectorias continuas  

## Comentarios personales

Desde una perspectiva práctica, el uso del Lite 6 para la generación de imágenes representa un ejemplo claro de cómo los robots industriales pueden adaptarse a tareas no tradicionales, como el dibujo o la escritura.

Un aspecto relevante es la simplicidad del control: al trabajar con coordenadas y trayectorias definidas, el sistema resulta intuitivo y fácil de implementar. Sin embargo, también presenta limitaciones, como la dependencia de una calibración adecuada y la precisión del posicionamiento para evitar errores en los trazos.

Además, este tipo de aplicaciones demuestra el potencial de los robots colaborativos en áreas creativas y educativas, más allá de los procesos industriales convencionales.
