# Consultar Informe Existencias Actuales

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU06 |
| Nombre | Consultar Informe Existencias Actuales |
| Actor | usuario |
| Descripción | El usuario consulta un informe de las existencias actuales de artículos, es decir, de todo el inventario que se encuentra en ese momento, por medio de oprimir un botón de impresora el usuario puede imprimir la lista de todos los artículos con el nombre, stock, precio por unidad, precio bruto. |
| Datos entrada | N/A |
| Datos salida | N/A |
| Requerimiento base | RQ02 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup | |
| Autor | Cristian Felipe Marin Benavides - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
| 1. Oprimir el botón con un icono de impresora | 3. Validar que los campos de los datos no estén vacíos |
|| 4. Validar que el stock sea un numero entero no negativo, y que el precio por unidad sea un numero flotante no negativo |
|| 5. Actualizar el articulo con el stock, el precio por unidad y la fecha y hora de la adición |
|| 6. Generar alerta con el mensaje "Articulo almacenado" |

## Flujo Alterno

| Paso | Solución |
| --- | --- |
|3. Los campos de los datos están vacíos | 3.1 No almaceno los datos |
|| 3.2 Mostrar mensaje en pantalla "Ingrese datos" |

| Paso | Solución |
| --- | --- |
| 4. El stock no es un numero entero positivo o el precio por unidad no es un numero flotante positivo | 4.1 No almaceno los datos |
|| 4.2 Mostrar mensaje en pantalla "stock no valido" o "precio por unidad no valido" |
|| 4.3 Mostrar mensaje en pantalla "Error, Ingrese nuevamente los datos" |

## Excepciones