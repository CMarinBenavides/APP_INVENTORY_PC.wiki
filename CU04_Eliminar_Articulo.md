# Eliminar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU04 |
| Nombre | Eliminar Articulo |
| Actor | usuario |
| Descripción | Eliminar articulo del inventario |
| Datos entrada | N/A |
| Datos salida | N/A |
| Requerimiento base | RQ04 |
| Precondiciones | El articulo debe estar registrado en el inventario |
| Postcondiciones | N/A |
| Dependencias | CU05 |
| Mockup | |
| Autor | Cristian Felipe Marin Benavides |

## Flujo

| Actor | Sistema |
| --- | --- |
| 1. Seleccionar articulo ||
| 2.Oprimir botón "Eliminar" | 3.Eliminar articulo |

# Excepciones

### Excepción 1
| Paso | Solución |
| --- | --- |
| 1. articulo no seleccionado | 1.1 No eliminar articulo |
|| 1.2 Mostrar mensaje "articulo no seleccionado" |
|| 1.3 Mostrar mensaje "Error articulo no seleccionado" |