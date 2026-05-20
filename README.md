# Proyecto Lógica: Katas de Python

Este repositorio contiene la resolución de una serie de ejercicios (katas) diseñados para fortalecer la lógica de programación utilizando **Python**. El proyecto abarca desde la manipulación de tipos de datos básicos hasta Programación Orientada a Objetos (POO) y manejo avanzado de excepciones.

## 🧠 Programación Funcional
Uno de los núcleos de este proyecto es la implementación de paradigmas de programación funcional para lograr un código más limpio, eficiente y declarativo. Se han utilizado las siguientes herramientas de Python:

### 1. Funciones de Orden Superior
Se han resuelto múltiples ejercicios utilizando las funciones integradas que permiten procesar colecciones de datos sin necesidad de bucles explícitos:

*   **`map()`**: Utilizada para transformar datos. Por ejemplo, para duplicar valores numéricos, calcular diferencias entre listas, convertir tuplas a strings o transformar caracteres a mayúsculas/minúsculas de forma masiva (Ejercicios 2, 4, 7, 12, 13 y 33).
*   **`filter()`**: Aplicada para la selección de datos bajo criterios específicos, como excluir mascotas prohibidas, filtrar palabras por longitud o extraer estudiantes con calificaciones de excelencia (Ejercicios 9, 14, 16, 18 y 20).
*   **`reduce()` (módulo `functools`)**: Implementada para operaciones que requieren la acumulación de valores, como convertir una lista de dígitos en un número entero único, calcular productos totales o concatenar cadenas de texto (Ejercicios 17, 22, 23 y 24).

### 2. Expresiones Lambda
Se han integrado funciones anónimas (`lambda`) para simplificar la sintaxis en operaciones rápidas, permitiendo pasar lógica directamente como argumento a las funciones de orden superior. Esto reduce la verbosidad del código y mejora la legibilidad.

### 3. Recursividad
Para problemas de naturaleza matemática jerárquica, se ha implementado recursividad (ej. cálculo del factorial en el Ejercicio 6), demostrando la capacidad de una función para llamarse a sí misma hasta alcanzar un caso base.

## 🛡️ Robustez y Control de Errores
El proyecto implementa mecanismos de control para asegurar la estabilidad del código frente a entradas inesperadas:
*   **Gestión de Excepciones:** Uso de bloques `try-except` para capturar errores de tipo (`ValueError`) y divisiones por cero (`ZeroDivisionError`).
*   **Excepciones Personalizadas:** Creación de la clase `ListaVaciaError` para manejar casos específicos donde los datos de entrada no cumplen con los requisitos mínimos del algoritmo (Ejercicio 10).

## 🚀 Pasos Seguidos
Para el desarrollo de este proyecto, se han seguido los siguientes hitos:

1.  **Análisis de Requisitos:** Lectura detallada de los enunciados para identificar las herramientas de Python necesarias.
2.  **Desarrollo Modular:** Resolución individual de cada kata, asegurando que cada función cumpla con su objetivo.
3.  **Implementación de Lógica Funcional:** Uso de `map`, `filter` y `reduce` para optimizar el tratamiento de colecciones.
4.  **Modelado de Objetos:** Diseño de clases (`Arbol`, `UsuarioBanco`) siguiendo las especificaciones de comportamiento y estado.
5.  **Pruebas de Caso de Uso:** Verificación de las funciones mediante los casos de uso proporcionados (ej. transferencias bancarias y gestión de árboles).
6.  **Documentación:** Inclusión de los enunciados originales como comentarios dentro del código para facilitar la revisión.

## 🛠️ Tecnologías Utilizadas
*   **Lenguaje:** Python 3.x
*   **Entorno:** Jupyter Notebook (.ipynb) / Python Script (.py)
*   **Librerías estándar:** `functools` (para `reduce`).

## 📂 Estructura del Repositorio
*   `resolucion_katas.ipynb`: Archivo con la resolución de los ejercicios y pruebas de salida.
*   `README.md`: Documentación del proyecto.

## 👤 Autor
*   **José Manuel López** - [xhemanue](https://github.com/xhemanue)
