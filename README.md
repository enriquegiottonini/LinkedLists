# LinkedLists

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

Pequeña biblioteca de listas ligadas genéricas, inmutables y persistentes con implementación recursiva de tiempo de ejecución amortizado O(1).
Implementación de Colas y de Pilas usando listas ligadas.

> **In English:** a small C library of generic, immutable and persistent linked lists, generated with
> macros, plus a queue and a stack built on top of them. Written for a Data Structures course.

## Autor
Enrique Alejandro Giottonini Herrera.
Estructura de Datos.
LCC.

## Descripción
El proyecto incluye dos folders:
    - include, para los headers.
    - src, para el código fuente.

Las listas ligadas fueron diseñadas con el enfoque de que las listas son NULL ó una cosa con un elemento y otra cosa. Las inicializo con una función constructor que reserva memoria con malloc.

Por el hecho de que las listas son inmutables, cualquier operación que le haga a una lista generara otra nueva, por lo tanto para llevar un registro de los mallocs que tengo que liberar al final de ejecutar el programa se utilizó un arreglo global que fuera guardando todas las direcciones donde se reservó memoria.

Implementar Colas y Pilas con listas ligadas fue más sencillo de lo que esperaba. Para las pilas solo se van insertando y eliminando los elementos en la cabeza. Para las colas dejé en la posición 0 a la tail y solo la head se va moviendo.


### Ejecutar el programa
Se utiliza GNU Makefile donde:

    make,
    make all: Genera todas los ejecutables de las pruebas.

    Para las prueba de cada implementación.
    make testLlist.
    make testQueue.
    make testStack.

    Para limpiar los ejecutables:
    make clean.

## Licencia

El código de este repositorio usa la licencia [GPL-3.0](LICENSE).
