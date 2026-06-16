# Matriz de pruebas

| No. | Caso de prueba | Datos usados | Resultado esperado | Resultado obtenido antes | Ajuste realizado | Resultado despues | Evidencia |
|---:|---|---|---|---|---|---|---|
| 1 | Cargar la pagina principal | Abrir `index.html` | La pagina carga sin errores criticos | Habia errores JS en consola | Se corrigio `app.js` | La pagina carga correctamente | captura_01_vscode.png |
| 2 | Registrar datos validos | Ana, leche, 25, lunes | Se agrega registro y aparece mensaje correcto | No registraba por flujo mal planteado | Se corrigio condicion de errores | Registro agregado correctamente | captura_04_sistema_funcionando.png |
| 3 | Responsable corto | Al, leche, 25, lunes | Mensaje de error por responsable corto | Validacion fallaba parcialmente | Se mantuvo validacion y se corrigio flujo | Muestra error | captura_error_responsable.png |
| 4 | Producto vacio | Ana, sin producto, 25, lunes | Mensaje de error por producto vacio | Se usaba asignacion en vez de comparacion | Se corrigio `datos.producto === ""` | Muestra error | captura_error_producto.png |
| 5 | Cantidad cero | Ana, leche, 0, lunes | Mensaje de error por cantidad invalida | Usaba `errors` inexistente | Se cambio por `errores` y validacion numerica | Muestra error | captura_error_cantidad.png |
| 6 | Dia vacio | Ana, leche, 25, sin dia | Mensaje de error por dia vacio | Dependia de otros errores | Se corrigio flujo de validacion | Muestra error | captura_error_dia.png |
| 7 | Clasificacion alta | Leche, 25 | Nivel Alta | Asignaba cantidad en la condicion | Se corrigio comparacion y conversion Number | Nivel Alta | captura_tabla.png |
| 8 | Clasificacion media | Maiz, 50 | Nivel Media | Clasificacion alteraba el valor | Se corrigio `clasificarCantidad` | Nivel Media | captura_tabla.png |
| 9 | Cargar datos de ejemplo | Clic en boton | Se cargan registros al hacer clic | Boton no cargaba correctamente | Se corrigio evento y funcion | Se cargan 3 registros | captura_ejemplos.png |
| 10 | Limpiar registros | Clic en boton | Tabla queda vacia y resumen vuelve a cero | Funcion no estaba conectada bien | Se agrego `limpiarRegistros` | Tabla limpia | captura_limpiar.png |
| 11 | Ejecutar tests | Abrir `tests.html` | Pruebas aprobadas | Varias pruebas fallaban | Se corrigieron funciones exportadas | Pruebas aprobadas | captura_05_tests_aprobados.png |

## Recomendacion

Las capturas se deben guardar en la carpeta `evidencias/`.
