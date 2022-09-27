# Consultar Informe Existencias Actuales

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU06 |
| Nombre | Consultar Informe Existencias Actuales |
| Actor | usuario |
| Descripción | El usuario consulta las existencias actuales de artículos, es decir, de todo el inventario que se encuentra en ese momento, por medio de oprimir el botón "Consultar" el usuario consigue la lista de todos los artículos con el nombre, stock, precio por unidad, precio bruto y la ultima modificación, la cual puede imprimir por medio de un botón con icono de impresora que aparecerá después de oprimir el botón "Consultar". |
| Datos entrada | N/A |
| Datos salida | N/A |
| Requerimiento base | RQ06 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup | ![CU06](https://user-images.githubusercontent.com/47839414/192650249-3336a4ad-3f50-406e-9526-4939f67c4f9e.png) |
| Autor | Cristian Felipe Marin Benavides - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
| 1. Oprimir el botón "Consultar" | 2. Validar que hayan artículos en el inventario |
|| 3. Mostrar lista de artículos con el nombre, stock, precio por unidad, precio bruto y la ultima modificación|

| Actor | Sistema |
| --- | --- |
| 1. Oprimir botón con el icono de impresora | 2. Abrir interfaz para imprimir lista de artículos |

## Flujo Alterno

| Paso | Solución |
| --- | --- |
| 2. No hay artículos en la BD | 2.1 Mostrar mensaje "No hay artículos en el inventario" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El modulo de persistencia no se encuentra habilitado | Guardar log del error y reiniciar aplicación |