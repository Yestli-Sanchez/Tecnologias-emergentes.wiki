# Introducción

En el contexto actual de la automatización industrial y la **Industria 4.0**, los sistemas robóticos han evolucionado hacia soluciones más flexibles, adaptables e inteligentes. Entre estas tecnologías destacan los **robots reconfigurables** y los **robots colaborativos (cobots)**, los cuales representan un cambio significativo respecto a los sistemas industriales tradicionales rígidos.

## Robots Reconfigurables

Los **robots reconfigurables** se caracterizan por su capacidad de modificar su estructura física, configuración o herramientas de trabajo para adaptarse a diferentes tareas y entornos, este tipo de robots amplía considerablemente los alcances de la automatización, permitiendo que un mismo sistema pueda desempeñar múltiples funciones sin necesidad de rediseños completos.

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
2. Configuración de parámetros de movimiento como velocidad y aceleración
3. Envío de comandos de trayectoria  
4. Ejecución de movimientos punto a punto  

Este esquema permite un control preciso del robot, necesario para tareas como el trazado de figuras o generación de imágenes.

## Control del robot para generación de imágenes

El control del Lite 6 se basa en la definición de trayectorias que el robot sigue para reproducir patrones sobre una superficie, estas trayectorias son generadas a partir de coordenadas previamente definidas.

En el ejemplo del repositorio, podemos ver que:

- Se utilizan movimientos lineales y articulares  
- El robot sigue secuencias de puntos (x, y, z)  
- Se controla el contacto con el papel mediante la coordenada Z  
- Se pueden generar figuras mediante la interpolación de trayectorias  

Este enfoque permite transformar coordenadas en trazos físicos.

## Herramienta empleada

Para la generación de imágenes, el robot utiliza un marcador el cual permite realizar trazos sobre papel.

El control se basa en:

- Subir y bajar el marcador 
- Mantener presión constante sobre la superficie  
- Seguir trayectorias continuas  

## Comentarios personales

Desde una perspectiva práctica, el uso del Lite 6 para la generación de imágenes representa un ejemplo claro de cómo los robots industriales pueden adaptarse a tareas no tradicionales, como el dibujo.

Al trabajar con coordenadas y trayectorias definidas, el sistema resulta intuitivo y fácil de implementar, pero también presenta limitaciones, como una calibración adecuada y la precisión del posicionamiento para evitar errores en los trazos.

# Resultados 
## Imagen generada
![WhatsApp Image 2026-04-13 at 5 46 51 PM](https://github.com/user-attachments/assets/9faa2e1f-4484-49af-a0a2-c812d2b79a14)

## Codigo empleado
```python
#!/usr/bin/env python3
# Software License Agreement (BSD License)
#
# Copyright (c) 2019, UFACTORY, Inc.
# All rights reserved.

import os
import sys
import time
import re

sys.path.append(os.path.join(os.path.dirname(__file__), '../../..'))
from xarm.wrapper import XArmAPI

# CONFIGURACION GENERAL
GCODE_FILES = [
    "star1.ngc",
    "star2.ngc",
    "star3.ngc",
]

# SAFE POSITION
SAFE_X = 281.5
SAFE_Y = -4
SAFE_Z = 356.8
SAFE_ROLL = 165.4
SAFE_PITCH = 26.4
SAFE_YAW = 155.8

# DRAW POSITION
DRAW_X = 284.7
DRAW_Y = 150
DRAW_Z = 194
DRAW_ROLL = 180.0
DRAW_PITCH = 0.0
DRAW_YAW = 0.0

# Altura de tránsito para moverse sin pegar
# Debe ser mayor que SAFE_Z y DRAW_Z
TRANSIT_Z = 250.0

# Pequeña elevacion para levantar antes/despues de dibujar
DRAW_LIFT_Z = 15.0

# Velocidades
SPEED_FAST = 100
SPEED_DRAW = 100
SPEED_LOW = 60

# OBTENER IP
if len(sys.argv) >= 2:
    ip = sys.argv[1]    
else:
    try:
        from configparser import ConfigParser
        parser = ConfigParser()
        parser.read('../robot.conf')
        ip = parser.get('xArm', 'ip')
    except:
        ip = input('Please input the xArm ip address: ')
        if not ip:
            print('input error, exit')
            sys.exit(1)

# FUNCIONES
def set_pose(arm, x, y, z, roll, pitch, yaw, speed=SPEED_FAST):
    arm.set_position(
        x=x,
        y=y,
        z=z,
        roll=roll,
        pitch=pitch,
        yaw=yaw,
        speed=speed,
        wait=True
    )


def go_vertical_up_current_pose(arm, target_z=TRANSIT_Z, speed=SPEED_FAST):
    code, pos = arm.get_position(is_radian=False)
    if code != 0:
        print("No se pudo leer la posicion actual")
        return

    current_x = pos[0]
    current_y = pos[1]
    current_roll = pos[3]
    current_pitch = pos[4]
    current_yaw = pos[5]

    set_pose(
        arm,
        current_x,
        current_y,
        target_z,
        current_roll,
        current_pitch,
        current_yaw,
        speed=speed
    )


def go_to_safe_pose(arm):
    # Subir verticalmente desde donde esté
    go_vertical_up_current_pose(arm, TRANSIT_Z, SPEED_FAST)

    # Moverse arriba de safe
    set_pose(
        arm,
        SAFE_X,
        SAFE_Y,
        TRANSIT_Z,
        SAFE_ROLL,
        SAFE_PITCH,
        SAFE_YAW,
        speed=SPEED_FAST
    )

    # Bajar a safe
    set_pose(
        arm,
        SAFE_X,
        SAFE_Y,
        SAFE_Z,
        SAFE_ROLL,
        SAFE_PITCH,
        SAFE_YAW,
        speed=SPEED_LOW
    )


def go_to_draw_pose(arm):
    # Subir verticalmente desde donde esté
    go_vertical_up_current_pose(arm, TRANSIT_Z, SPEED_FAST)

    # Moverse arriba de draw
    set_pose(
        arm,
        DRAW_X,
        DRAW_Y,
        TRANSIT_Z,
        DRAW_ROLL,
        DRAW_PITCH,
        DRAW_YAW,
        speed=SPEED_FAST
    )

    # Bajar a una altura un poco arriba de la draw position
    set_pose(
        arm,
        DRAW_X,
        DRAW_Y,
        DRAW_Z + DRAW_LIFT_Z,
        DRAW_ROLL,
        DRAW_PITCH,
        DRAW_YAW,
        speed=SPEED_LOW
    )

    # Bajar a la draw position exacta
    set_pose(
        arm,
        DRAW_X,
        DRAW_Y,
        DRAW_Z,
        DRAW_ROLL,
        DRAW_PITCH,
        DRAW_YAW,
        speed=SPEED_LOW
    )


def lift_from_draw(arm):
    set_pose(
        arm,
        DRAW_X,
        DRAW_Y,
        DRAW_Z + DRAW_LIFT_Z,
        DRAW_ROLL,
        DRAW_PITCH,
        DRAW_YAW,
        speed=SPEED_LOW
    )


def parse_xy_from_line(line):
    x_match = re.search(r'X(-?\d+\.?\d*)', line)
    y_match = re.search(r'Y(-?\d+\.?\d*)', line)

    if x_match and y_match:
        xx = float(x_match.group(1))
        yy = float(y_match.group(1))
        return xx, yy
    return None, None


def draw_gcode_file(arm, filepath):
    if not os.path.exists(filepath):
        print(f'No existe el archivo: {filepath}')
        return

    with open(filepath, 'r') as fp:
        lines = sum(1 for _ in fp)
    print(f'Total Number of lines in {filepath}: {lines}')

    cont = 0
    start_time = time.time()

    # Ir al punto de partida del dibujo
    go_to_draw_pose(arm)

    with open(filepath, 'r') as gcode:
        for line in gcode:
            line = line.strip()
            xx, yy = parse_xy_from_line(line)

            if xx is None or yy is None:
                continue

            # El dibujo parte desde DRAW_POSITION
            # y mantiene la misma altura DRAW_Z
            target_x = DRAW_X - xx
            target_y = DRAW_Y - yy
            target_z = DRAW_Z

            set_pose(
                arm,
                target_x,
                target_y,
                target_z,
                DRAW_ROLL,
                DRAW_PITCH,
                DRAW_YAW,
                speed=SPEED_DRAW
            )

            cont += 1
            if cont % 100 == 0:
                print(f'{cont} lines. Lines to finish {lines - cont}')

    print(f'Archivo terminado: {filepath}')
    print("--- %s seconds ---" % (time.time() - start_time))

    # Levantar un poco al terminar el color
    set_pose(
        arm,
        DRAW_X,
        DRAW_Y,
        DRAW_Z + DRAW_LIFT_Z,
        DRAW_ROLL,
        DRAW_PITCH,
        DRAW_YAW,
        speed=SPEED_LOW
    )


def wait_for_color_change(arm, color_number):
    print(f'\n=== CAMBIO DE COLOR {color_number} ===')
    print('El brazo ira a la SAFE POSITION para que cambies el color.')
    go_to_safe_pose(arm)
    input(f'Cambia al color {color_number} y presiona ENTER para continuar...')

# PROGRAMA PRINCIPAL
arm = XArmAPI(ip)
arm.motion_enable(enable=True)
arm.set_mode(0)
arm.set_state(state=0)

try:
    print("Yendo a SAFE POSITION...")
    go_to_safe_pose(arm)
    print("SAFE POSITION alcanzada")
    print(arm.get_position(), arm.get_position(is_radian=True))

    print("\nIniciando dibujo por colores...")

    for i, gcode_file in enumerate(GCODE_FILES, start=1):
        print(f'\n===== DIBUJANDO COLOR {i}: {gcode_file} =====')
        draw_gcode_file(arm, gcode_file)

        if i < len(GCODE_FILES):
            wait_for_color_change(arm, i + 1)

    print("\nDibujo completo terminado.")
    print("Regresando a SAFE POSITION...")
    go_to_safe_pose(arm)

finally:
    arm.disconnect()
```

## Video de ejecución

[![Video del experimento](https://img.youtube.com/vi/gEpx69JTDCo/0.jpg)](https://youtu.be/gEpx69JTDCo)
### Negro
[![Video del experimento](https://img.youtube.com/vi/RUvikn9Elaw/0.jpg)](https://youtu.be/RUvikn9Elaw)
### Azul
[![Video del experimento](https://img.youtube.com/vi/R06mC2llcWI/0.jpg)](https://youtu.be/R06mC2llcWI)
### Rojo
[![Video del experimento](https://img.youtube.com/vi/MlYhe0bAodk/0.jpg)](https://youtu.be/MlYhe0bAodk)

# Conclusión

A partir del desarrollo del experimento, se logró comprender el funcionamiento de la API empleada para el control del robot Lite 6 mediante la librería de Python, esta API permite establecer una comunicación directa con el manipulador a través de comandos estructurados, facilitando la ejecución de movimientos y la configuración de parámetros.

El uso de funciones como el posicionamiento cartesiano y los movimientos articulares muestran que el control del robot se basa en la definición de trayectorias y en la manipulación precisa de coordenadas, esto permite traducir instrucciones digitales en acciones físicas, como la generación de trazos sobre papel.

Sin embargo, también se identificó que el correcto funcionamiento del sistema depende en gran medida de una adecuada configuración inicial, así como de la calibración del entorno de trabajo, cometer errores en estos aspectos pueden afectar la precisión de los movimientos y la calidad de los resultados obtenidos.

Por otra parte, el uso de **gemelos digitales** representa una herramienta fundamental para el desarrollo y validación de este tipo de aplicaciones. Un gemelo digital permite replicar virtualmente el comportamiento del robot y su entorno, lo que posibilita realizar simulaciones del proceso de ensamblaje o de generación de trayectorias antes de su ejecución real. 