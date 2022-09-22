# Identificación

| Campo | Información |
| --- | --- |
| Código | CU03 |
| Autor | Cristian Felipe Marin Benavides |
| Nombre | Modificar Articulo |
| Descripción | Modificar el nombre, stock y precio por unidad del artículo el cual se busca por medio del nombre o serial del tipo de articulo. Al momento de modificar el articulo queda registrada la fecha y hora de la ultima modificación. |
| Datos entrada | nombre y/o serial, stock y precio por unidad |
| Datos salida | N/A |
| Actor | usuario |
| Requerimiento base | RQ03 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Mockup | |

# Flujo

| Actor | Sistema |
| --- | --- |
| 1. Ingresar datos de entrada (nombre o serial) ||
| 2.Oprimir botón "Buscar" | 3. Validar que el campo de nombre o serial no este vacío |
|| 4. Validar que el nombre no contenga caracteres especiales y que el serial sea un entero no negativo |
|| 5. consultar articulo |
|| 6. Mostrar alerta "Articulo encontrado" |
| 7. Ingresar datos de entrada (stock, nombre, serial y precio por unidad) ||
| 8. Oprimir el botón "Actualizar"  | 9. Validar que el campo modificado no este vacío |
|| 10. Validar que el stock sea un numero entero no negativo y que el valor por unidad sea un numero flotante no negativo |
|| 11. Modificar el articulo con los campos modificados, y la fecha y hora de la ultima modificación |
|| 12. Almacenar articulo | 

# Excepciones

## Excepción 1
| Paso | Solución |
| --- | --- |
|3. El campo modificado esta vacío | 3.1 No almaceno los datos del campo vacío |
|| 3.2 Mostrar mensaje en pantalla "El dato (campo vacío) no será modificado" |

## Excepción 2
| Paso | Solución |
| --- | --- |
| 4. El stock no es un numero entero positivo, el serial no es numero entero positivo, el precio por unidad no es un numero flotante positivo o el nombre contiene caracteres especiales | 4.1 No almaceno los datos |
|| 4.2 Mostrar mensaje en pantalla "El (dato no valido) no es valido" |
|| 4.3 Mostrar mensaje en pantalla "Error, Ingrese nuevamente los datos" |