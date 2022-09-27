# Consultar Informe Existencias 

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU06 |
| Nombre | Consultar Informe Existencias |
| Actor | usuario |
| Descripción | El usuario consulta las existencias actuales de artículos, es decir, de todo el inventario que se encuentra en ese momento, por medio de oprimir del boton "Consultar" el usuario consigue la lista de todos los artículos con el nombre, stock, precio por unidad y precio bruto, la cual puede imprimir por medio de un boton con icono de impresora. En caso de que el usuario de antemano ingrese un nombre o serial de un articulo consigue la lista con la información de dicho articulo o resultados similares.|
| Datos entrada | N/A |
| Datos salida | N/A |
| Requerimiento base | RQ06 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup | |
| Autor | Cristian Felipe Marin Benavides - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
| 1. Oprimir el botón "Consultar" | 2. Validar que hayan artículos en la BD |
|| 3. Guardar lista de artículos con el nombre, stock, precio por unidad y precio bruto en PDF |
|| 4. Abrir interfaz para imprimir |

## Flujo Alterno

| Paso | Solución |
| --- | --- |
| 2. No hay artículos en la BD | 2.1 Mostrar mensaje "No hay artículos para imprimir" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El modulo de persistencia no se encuentra habilitado | Guardar log del error y reiniciar aplicación |