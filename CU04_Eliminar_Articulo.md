# Eliminar Articulo

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU04 |
| Nombre | Eliminar Articulo |
| Actor | usuario |
| Descripción | El usuario elimina el articulo por completo de la BD mediante oprimir el botón con un icono de una caneca de basura que se encuentra al lado de la información del articulo en la columna de opciones. |
| Datos entrada | N/A |
| Datos salida | N/A |
| Requerimiento base | RQ04 |
| Precondiciones | El articulo debe estar registrado en el inventario y el usuario debió buscar previamente el articulo |
| Postcondiciones | N/A |
| Dependencias | CU05 |
| Mockup | ![CU04](https://user-images.githubusercontent.com/47839414/192643729-c781ce74-1b8a-4965-ba60-0e121a27e69e.png) |
| Autor | Cristian Felipe Marin Benavides - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
| 1.Oprimir botón con el icono de una caneca de basura | 2. Eliminar articulo |
| | 3. Mostrar alerta con mensaje "¡Articulo eliminado satisfactoriamente!" |

## Flujo Alterno

## Excepciones

| Excepción | Solución |
| --- | --- |
| El modulo de persistencia no se encuentra habilitado | Guardar log del error y reiniciar aplicación |