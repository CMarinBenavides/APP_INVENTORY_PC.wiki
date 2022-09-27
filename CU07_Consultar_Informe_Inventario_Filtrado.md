# Consultar Informe Artículos Filtrados

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU07 |
| Nombre | Consultar Informe Artículos Filtrados |
| Actor | usuario |
| Descripción | El usuario consulta el articulo por medio de oprimir el botón "Consultar" el usuario consigue la lista filtrada del artículo o artículos similares con el nombre, stock, precio por unidad, precio bruto y la ultima modificación, la cual puede imprimir por medio de un botón con icono de impresora que aparecerá después de oprimir el botón "Consultar" al lado del artículo en la columna de opciones para imprimir la información solo de dicho artículo y al lado del botón "Consultar" para imprimir todos los artículos filtrados. |
| Datos entrada | N/A |
| Datos salida | N/A |
| Requerimiento base | RQ06 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup | ![CU07](https://user-images.githubusercontent.com/47839414/192651601-c7a786c4-f6f0-4a74-9196-b85bf049c0ca.png) |
| Autor | Cristian Felipe Marin Benavides - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
| 1. Oprimir el botón "Consultar" | 2. Validar que hayan artículos en el inventario |
|| 3. Mostrar lista de los artículos filtrados con su nombre, stock, precio por unidad, precio bruto y la ultima modificación |

| Actor | Sistema |
| --- | --- |
| 1. Oprimir botón con el icono de impresora al lado del artículo | 2. Abrir interfaz para imprimir información del artículo |

| Actor | Sistema |
| --- | --- |
| 1. Oprimir botón con el icono de impresora al lado del botón "Consultar" | 2. Abrir interfaz para imprimir lista de artículos filtrados |

## Flujo Alterno

| Paso | Solución |
| --- | --- |
| 2. No hay artículos en el inventario | 2.1 Mostrar mensaje "No hay artículos en el inventario" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El modulo de persistencia no se encuentra habilitado | Guardar log del error y reiniciar aplicación |