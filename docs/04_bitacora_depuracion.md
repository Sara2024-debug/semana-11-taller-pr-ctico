# Bitacora de depuracion

## Datos del estudiante

- Nombre: Sara Nikol Salgado Villada
- Grupo: Grupo mañana
- Fecha: 28/05/2026
- Trabajo individual o pareja: Individual
- Integrante 2, si aplica: No aplica

## Tabla de errores encontrados

| No. | Error encontrado                                | Tipo de error | Archivo y linea aproximada         | Como lo detecte                 | Correccion aplicada                                | Prueba realizada           | Estado final |
| --: | ----------------------------------------------- | ------------- | ---------------------------------- | ------------------------------- | -------------------------------------------------- | -------------------------- | ------------ |
|   1 | Se asignaba producto vacío en vez de comparar   | Lógico        | js/app.js / validarRegistro        | Lectura del código y tests      | Cambié `=` por `===`                               | Producto vacío             | Corregido    |
|   2 | Se usaba `errors` en vez de `errores`           | Referencia    | js/app.js / validarRegistro        | Consola                         | Cambié `errors` por `errores`                      | Cantidad cero              | Corregido    |
|   3 | `cantidad = 0` alteraba el valor                | Lógico        | js/app.js / clasificarCantidad     | Tests fallando                  | Convertí cantidad a Number y comparé correctamente | Clasificación alta/media   | Corregido    |
|   4 | Cantidad llegaba como texto                     | Tipo          | js/app.js / obtenerDatosFormulario | Resultado de resumen incorrecto | Convertí cantidad con `Number()`                   | Resumen numérico           | Corregido    |
|   5 | Condición permitía avanzar cuando había errores | Flujo         | js/app.js / registrarProduccion    | Prueba manual                   | Cambié a `errores.length > 0`                      | Registro válido e inválido | Corregido    |
|   6 | Ciclo recorría una posición de más              | Lógico        | js/app.js / renderTabla            | Error al cargar registros       | Cambié `<=` por `<`                                | Tabla con ejemplos         | Corregido    |
|   7 | Total iniciaba como texto                       | Tipo          | js/app.js / calcularResumen        | Total concatenado               | Cambié `""` por `0`                                | Total y promedio           | Corregido    |
|   8 | Botón limpiar no tenía limpieza completa        | Evento        | js/app.js                          | Prueba manual                   | Agregué `limpiarRegistros`                         | Clic en limpiar            | Corregido    |

## Reflexion tecnica

1. Cual fue el error mas dificil de identificar y por que?

Respuesta:
El error más difícil fue el de asignación en lugar de comparación, porque el código podía parecer correcto a simple vista, pero cambiaba el valor del producto o de la cantidad y dañaba la lógica del sistema.

2. Que utilidad tuvo la consola del navegador?

Respuesta:
La consola ayudó a identificar errores de referencia y a verificar si el archivo JavaScript estaba funcionando. También permitió confirmar que después de corregir no quedaban errores críticos.

3. Que aprendiste sobre el control de flujos en JavaScript?

Respuesta:
Aprendí que las condiciones y ciclos deben estar bien planteados para que el programa tome decisiones correctas. Un `if` mal escrito o un ciclo con un límite incorrecto puede dañar todo el resultado.

4. Que buenas practicas aplicarias en tu proximo proyecto?

Respuesta:
Probaría cada función por separado, revisaría la consola constantemente, usaría nombres claros y documentaría los errores apenas los encuentre.
