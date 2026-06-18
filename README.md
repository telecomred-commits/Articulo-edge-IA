# Articulo-edge-IA
# Dataset de Movimiento: Reposo, Suave y Brusco
Este repositorio contiene un dataset con aproximadamente **45.000 muestras** de datos de movimiento en los ejes X,y y Z. Cada muestra está organizada en **6 columnas**, correspondientes a las señales registradas por el sensor de movimiento durante tres condiciones principales:
* Movimiento en reposo
* Movimiento suave
* Movimiento brusco
## Descripción del dataset
El dataset fue elaborado a partir de un prototipo físico basado en un **ESP32**, conectado a un **giroscopio/MPU6050** y a una **pantalla OLED** para la visualización de información durante las pruebas. El sistema permitió capturar señales de movimiento en diferentes condiciones de uso.
Las muestras fueron tomadas a partir de pruebas realizadas con **cinco usuarios**, con el propósito de obtener datos representativos para el análisis y posterior entrenamiento de un modelo de inteligencia artificial orientado a la clasificación de patrones de movimiento.
## Proceso realizado
El desarrollo del dataset y del modelo incluyó las siguientes etapas:
1. Captura de muestras mediante el prototipo con ESP32, giroscopio/MPU y pantalla OLED.
2. Registro de datos asociados a los estados de reposo, movimiento suave y movimiento brusco.
3. Limpieza y organización de la información recolectada.
4. Análisis exploratorio de los datos.
5. Verificación del modelo de inteligencia artificial a utilizar.
6. Entrenamiento del modelo inteligente para la clasificación de patrones de movimiento.
7. Elaboración del código inteligente para su integración en el sistema embebido.
## Prototipo convencional
El modelo convencional del sistema puede revisarse en Wokwi:
https://wokwi.com/projects/460327670730930177
## Prototipo con modelo inteligente
Luego del procesamiento de los datos y del entrenamiento del modelo, se obtuvo una versión inteligente del sistema, disponible en Wokwi:
https://wokwi.com/projects/460327661113390081

## Objetivo del repositorio

Este repositorio documenta el proceso de construcción del dataset, el tratamiento de los datos y la integración de un modelo de inteligencia artificial en un sistema embebido basado en ESP32 para clasificar patrones de movimiento en reposo, suave y brusco.
