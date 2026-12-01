# Ejemplo de excepciones en Java

## Descripción
Ejercicio de Java para practicar el tratamiento de excepciones mediante `try`, `catch` y `finally`, la captura múltiple de excepciones y el orden correcto de los bloques `catch`.

## Parte A: Lectura por teclado
Se utiliza `Scanner` para solicitar un número entero y `Integer.parseInt()` para convertirlo. Si el dato no es válido, se captura `NumberFormatException` y se vuelve a pedir.

El bloque `finally` muestra «Fin de la lectura» en cada intento. Se incluye un comentario indicando que, si hay dos errores antes de acertar, `finally` se ejecuta tres veces.

## Parte B: Captura múltiple
Se utiliza el número introducido como índice de un array de cinco posiciones. Se emplea un único bloque `catch` para capturar `NumberFormatException` y `ArrayIndexOutOfBoundsException`, mostrando un mensaje cuando el dato no es válido.

Se comprueban los casos:
- `abc`: error de formato numérico.
- `7`: índice fuera de los límites del array.
- `2`: acceso correcto al array.

## Parte C: Orden de los bloques catch
Se prueba primero un `catch (Exception e)` seguido de `catch (NumberFormatException e)`, anotando el error de compilación porque la excepción específica queda detrás de una general.

Después se invierte el orden y se comprueba que compila correctamente. Las excepciones específicas deben ir antes que las generales para evitar que un bloque anterior capture excepciones que deberían llegar a otro posterior.

## Conceptos importantes
Excepciones, `try`, `catch`, `finally`, `Scanner`, `NumberFormatException`, multi-catch y jerarquía de excepciones.

## Conclusión
El ejercicio permite comprender cómo controlar errores durante la ejecución, repetir operaciones cuando los datos no son válidos y organizar correctamente los bloques de captura de excepciones.
